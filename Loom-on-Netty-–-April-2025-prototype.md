- Custom scheduler (VirtualThread.scheduler) that interleaves normal Netty IO work on the carrier with running continuations. 
- Run pinning IO ops (select and epoll/io_uring equivalents) next to the virtual threads that handle higher-level user code (REST controllers).  
- Reduced context switch latency 
- Simpler scheduling -> reduced CPU usage / better throughput 
- "Client affinity": HTTP calls made by the controller can run on the same event loop 

## Benchmarks

![image](https://github.com/user-attachments/assets/1c435107-3988-48eb-bcfe-98c8db3e699f)

![image](https://github.com/user-attachments/assets/50ec00a8-0701-462f-82b1-30519ef31802)
    
- Loom-on-netty (pink) has latency between reactive (orange) and normal loom (blue) 
- CPU usage is similar to reactive, roughly half that of normal loom 
- With higher RPS, latency approaches loom, but CPU usage and latency remain closer to reactive 

## Necessary APIs

1. Setting the virtual thread scheduler, this is essential 
2. Access to the carrierThread is used for optimizations (e.g. skipping superfluous wakeups), but could be replaced by access to the scheduler of the current vthread 
3. For deadlock workaround experiment: Getting the thread of a continuation, to treat some continuations specially (cannot be done via special scheduler, since the scheduler is inherited to child virtual threads)

Setting the scheduler for new virtual threads using a ScopedValue could solve (1) and (3).

## Deadlock problem

If IO code (running on the carrier) and virtual threads share a lock, a deadlock where the carrier waits for a lock held by a continuation the carrier cannot yet run could occur. Potential solutions:

- Run more of the IO code (eg HTTP parsing) on a virtual thread, eliminating exposure to locks. Potentially has performance implications, lots of switching to vthreads.
- Run *all* of the IO code on a virtual thread, including select(). Needs special care because the selector can pin (native selector implementations e.g. io_uring). Needs API (3).
- Intercept when the carrier thread is parked. Can of worms we don't want to open.

[Reproducer test](https://github.com/mariofusco/loom-experiments/blob/main/src/main/java/org/mfusco/loom/experiments/LoomDeadlockMain.java)