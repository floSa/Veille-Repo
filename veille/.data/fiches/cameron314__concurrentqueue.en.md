# cameron314/concurrentqueue

> **C++11 lock-free queue** with multiple producers and consumers, in a single header.

## The problem
Lock-protected queues become a bottleneck between threads.
The cited alternatives (Boost, TBB) impose constraints on types.

## What it actually does
`concurrentqueue.h` provides a queue safe for any number of threads, with bulk operations.
It is made of per-producer sub-queues; tokens speed up access.
A blocking version adds `wait_dequeue` and timeouts through a lightweight semaphore.
Memory can be preallocated, and `try_enqueue` never allocates.

## How it is wired
```mermaid
flowchart TD
  B["blockingconcurrentqueue.h"] --> A["concurrentqueue.h"]
  B --> C["lightweightsemaphore.h"]
  D["c_api"] --> A
  T["tests/unittests"] --> A
  BM["benchmarks.cpp"] --> A
```

## Trying it
```bash
cd build
make benchmarks
bin/benchmarks
vcpkg install concurrentqueue
```

## Cost and gotchas
Free; copying the header is enough (g++ 4.8 or VS2012 minimum). The queue is neither linearizable nor sequentially consistent.
Ordering between distinct producers is not guaranteed, and `try_enqueue` can fail under contention.

## What it is not
Not designed for NUMA architectures. Not an inter-process message broker.

## Alternatives
No identifiable alternative repository; the README points to the author's own single-producer, single-consumer queue.

## For you
Worth watching if you write a C++ extension for multithreaded inference or ingestion; otherwise no direct use in Python.
