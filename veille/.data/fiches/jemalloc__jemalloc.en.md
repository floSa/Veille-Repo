# jemalloc/jemalloc

> **Memory allocator** that limits fragmentation for highly concurrent C and C++ programs.

## The problem
A long-running multi-threaded process can see its memory swell through fragmentation and contention with the default allocator.

## What it actually does
Replaces `malloc` with per-thread caches and multiple arenas.
Returns unused pages to the system through a decay mechanism, with a background thread.
Offers heap profiling, statistics and tuning.
It has served as FreeBSD's allocator since 2005.

## How it is wired
```mermaid
flowchart TD
  api["jemalloc.c"] --> tc["tcache.c"]
  tc --> arena["arena.c"]
  arena --> ext["extent.c"]
  ext --> os["pages.c"]
  bg["background_thread.c"] --> ext
  api --> prof["prof.c"]
```

## Trying it
No command in the README: the build is described in the INSTALL file.

## Cost and gotchas
Free; terms in COPYING. The gain depends on the workload and has to be measured, it is not a given.

## What it is not
Not a garbage collector nor a leak detector as such.
Does not reduce the memory your code actually allocates.

## Alternatives
None cited in the README.

## For you
Worth knowing for an inference or processing service whose resident memory climbs: try it by preloading before hunting for a leak; otherwise no action.
