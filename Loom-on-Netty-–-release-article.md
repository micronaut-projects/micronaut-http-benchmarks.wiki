Micronaut HTTP Server Netty 4.9 introduces a new, experimental "loom carrier mode" for the Netty event loop. The prototype uses internal JDK APIs to run virtual threads directly on the event loop, under control of the framework, aiming for the convenience virtual threads provide without compromising on performance that is normally only available with asynchronous code.

## The Netty threading model

Netty is a general-purpose framework for networking applications. Years of development have gone into some of the fastest protocol implementations available for the JVM. The use of native libraries to replace JDK APIs, such as the io_uring-based transport or the OpenSSL-based TLS implementation, push performance further. This has made it the natural choice for the basis of "next generation" web servers, such as Micronaut HTTP, Vert.x and Spring WebFlux.

From the ground up, Netty is designed with an asynchronous programming model. Whereas traditional networking frameworks spin up a thread for each connection and use blocking operations to read from or write to the connection, Netty uses only a few threads, so-called *event loops*, that can each serve many connections.

The most well-known advantage of this programming model is straight-forward: You need fewer threads. Platform threads (as opposed to the new virtual threads) require a fairly large amount of memory for the stack, causing problems when dealing with thousands of connections. Each new connection requires starting up a new thread, which can be expensive. Switching between processing different connections requires an expensive context switch.

But the benefits don't stop there. New APIs and protocols are designed with this programming model in mind. For example, HTTP/2 bundles many requests on the same connection. Processing these streams in a synchronous fashion would need a thread for each request, and logic to distribute data to these threads. Similarly, Linux' new io_uring API, which offers superior IO performance by saving on syscalls, is modeled for a single user mode platform thread consuming the data of many asynchronous IO operations.

Finally, there are gains to be had from sharing resources among connections but not among event loops. A pool of IO buffers does not need complicated (and slow!) synchronization operations to function if it is restricted to an event loop where all multitasking is cooperative and no other threads can interfere. 

The big downside to asynchronous programming is the added complexity, however. Code on the event loop must not block: Doing so will not only stall progress for the current connection, but potentially many others as well. In Netty, decoders must always verify that enough input data is available before decoding, and save their progress to fields when there isn't. In higher-level frameworks built on Netty, network operations often use callbacks or reactive streams that will complete asynchronously with the operation. The difficulty of debugging such code is notorious. Wouldn't it be nice to write "normal" blocking code, but still get the benefits of asynchronous code? Enter virtual threads.

## Virtual Threads

Many approaches have been tried to make asynchronous programming easier in various languages. The JDK team has chosen an ambitious one: Virtual threads that behave almost identically to platform threads. As opposed to async-await or Kotlin's suspended functions, this requires no change to (most) existing blocking code to work. This is a great benefit to the large existing ecosystem that still uses blocking operations, but it's also convenient for "rarely blocking" code. For example, a log statement is usually thrown around without a callback waiting for its completion, but may block in rare situations. You still want to avoid blocking the event loop then.

Virtual threads are less memory intensive than platform threads, they are relatively cheap to start, and when a virtual thread goes idle, the carrier thread can pick up another without a heavy context switch. We can start a virtual thread for every connection or every HTTP/2 request with no issue.

Virtual threads work using *continuations*. When there is an operation that needs to block, the JVM saves the stack of the virtual thread into the continuation and returns control to the carrier thread, which can proceed with another virtual thread in the meantime. When the first virtual thread is unblocked, the continuation will be submitted again, the thread stack will be restored, and execution can continue.

The separation of responsibilities to make this happen in the JDK is quite neat. A continuation is simply a `Runnable` that is submitted to an `Executor`. When the continuation needs to suspend again, `Runnable.run()` finishes. When the thread is resumed, the continuation is resubmitted using `Executor.execute(Runnable)`. The `Executor` implementation is fully Java.

The `Executor` used for virtual threads in the JDK is a dedicated `ForkJoinPool`. This pool compromises between *locality* and *progress*: Each platform thread has a local queue and the submission logic tries to avoid moving tasks between platform threads unnecessarily, but if a task "hogs" a platform thread e.g. for a long CPU-intensive operation, other platform threads can *steal* queued tasks to make sure they progress anyway. This approach works reasonably well, but when combined with Netty, there are some drawbacks.

## The problems with `ForkJoinPool` (FJP)

Say we have a Netty-based web server and want to run each request on a virtual thread for user convenience. The first dilemma is where to run the event loop. If we run the event loop as a virtual thread on the FJP, request tasks can run on the same carrier thread without a context switch. Two major issues prevent us from doing this, however: The native transports, and the FJP stealing behavior.

In Netty, the most performant transport implementations use native code. In this native code, Netty sends off system calls that may block the current thread until data becomes available. The JVM cannot suspend the virtual thread in this case–the carrier thread is stuck even though it's not busy and could be running continuations. The second issue is that the FJP may transfer the event loop to another platform thread between different iterations. This is forbidden e.g. by io_uring. If we want to use io_uring, we must ensure that the event loop remains on the same platform thread throughout its lifetime. That leaves us only the option to run the event loop outside the FJP, which means we have to live with the cost of context switching between the FJP and the event loop for every request and response.

Another problem with FJP is that while it tries to keep virtual threads local, framework-level knowledge is missing. We've seen benchmarks where a bunch HTTP/2 requests that come in on one connection would end up being distributed all over the FJP, leading to large synchronization overhead when the responses have to be merged back into a single TCP connection. In the other direction, when using a DB connection pool, we can gain some performance by picking DB connections that run on the same event loop as the server connection. Shoutout to Vert.x in particular for making this easy–and benefiting from it in benchmarks.

## A framework-level solution

I've described above the abstraction the JDK uses internally to run virtual threads. The FJP is simply used as an `Executor`. What if we were to replace this `Executor` with something we have more control over? The necessary APIs are private–we need the `--add-opens=java.base/java.lang=ALL-UNNAMED` JVM argument, and a healthy dose of reflection–but they do exist. With the loom carrier prototype, we make that option available for you to try.

For every event loop, there is a carrier thread. The event loop itself runs on a virtual thread on that carrier thread, but is treated specially. The event loop will only enter the native blocking code if the carrier thread really is idle and there are no other virtual threads to run. On the other side, when a virtual thread is submitted to the carrier while the event loop is sleeping in native code, we wake the event loop and return control to the carrier so that we can run the submitted work. This way, we resolve the event loop on FJP issues listed above.

When a request comes in, a virtual thread is created on the same carrier thread, so that we don't need to context switch. We can even go a step further with *immediate run*: Inside an event loop `read` event handler, we can submit the request processing task, `yield` the event loop thread, run the request handler virtual thread, and then return to the event loop. The response is available before the event loop even finishes with its `read` handler. When this works out, the performance advantage can be significant, in particular when the same read event contains multiple requests that can have their responses batched–something we could only achieve with async code before. When it doesn't work out and the controller has to block, we don't get this benefit, but the event loop doesn't come crashing to a halt either. The best of both worlds.

![image](https://github.com/user-attachments/assets/3dd41c86-0003-484a-b9fd-29e501ba89f4)

Figure 1: Simple 'Hello World' style benchmark latency histogram. At low request rates, latency and CPU usage of the loom carrier (pink) is between that of async (orange) and loom FJP (blue). Maximum request rate (not shown) also lies between async (best) and FJP.

