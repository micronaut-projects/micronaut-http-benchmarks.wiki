## Problem statement

Some objects are big enough that reuse leads to performance benefits, but not big enough to justify atomic operations for pooling. One netty example is [RecyclableArrayList](https://github.com/netty/netty/blob/4.2/common/src/main/java/io/netty/util/internal/RecyclableArrayList.java): When decoding incoming packets, decoders put their output (e.g. `HttpHeader` objects) into this list to be processed downstream. The list usually remains small (one or two elements), but allocation incl. backing array would be expensive. Reuse of the list helps, here.

With virtual threads, reuse based on ThreadLocal is too expensive. Virtual threads are too short-lived to make reuse via ScopedValue viable.

JDK team would likely prefer no framework-level recycling, and for the JDK to improve allocation performance, but improvements may be years off, and tradeoffs may make improvements at the JDK level nonviable.

## Proposal

Extremely light pooling at the carrier level.

```java
interface Recycler<T> {
  static <T> Recycler<T> create() { ... }

  /** Return previously-released object, or null if no object is available */
  @Nullable
  T acquire();

  /** Release an object for a future acquire call */
  void release(T obj);
}

class Decoder {
  static final Recycler<List<Object>> RECYCLER = Recycler.create();

  void decode() {
    List<Object> output = RECYCLER.acquire();
    if (output == null) output = new ArrayList<>();
    
    ...

    output.clear();
    RECYCLER.release(output);
  }
}
```

- No atomics necessary, can stick with plain reads/writes
- Pool acquire/release can use a short virtual thread pin instead of a lock to prevent preemption/rescheduling while accessing the carrier ThreadLocal
- Investigate ThreadLocal performance, netty has its own FastThreadLocal that contributes to recycler performance
- Investigate whether object cleanup should be implemented (e.g. releasing native resources when the thread dies)
- Investigate whether a multi-element queue is preferable, or a single-element recycler is better