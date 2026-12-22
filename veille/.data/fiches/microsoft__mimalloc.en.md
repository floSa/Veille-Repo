# microsoft/mimalloc

> **General-purpose memory allocator replacing malloc, for C, C++ programs and runtimes.**

## The problem
The system allocator can fragment memory and create contention in multithreaded programs.

## What it actually does
Replaces `malloc` by preloading or through the `mi_` API. Free lists are sharded per page and cross-thread frees are done with a single CAS. It purges empty pages, offers separate heaps and secure or guarded modes against overflows.

## How it is wired
```mermaid
flowchart TD
  API["mimalloc.h"] --> A["alloc.c"]
  API --> F["free.c"]
  A --> P["page.c"]
  F --> P
  P --> AR["arena.c"]
  AR --> OS["os.c"]
  OS --> PR["prim/prim.c"]
```

## Trying it
```bash
mkdir -p out/release
cd out/release
cmake ../..
make
sudo make install
```

## Cost and gotchas
Free. Secure mode costs about 10 %; large OS pages are neither purgeable nor shareable.

## What it is not
Not a leak profiler. The announced gains come from the author's benchmarks: measure them on your own workload.

## Alternatives
The README cites jemalloc and tcmalloc as points of comparison, without a repository link.

## For you
A cheap trial with `LD_PRELOAD` on an inference service or a heavy job that swells in memory.
