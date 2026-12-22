# libuv/libuv

> Cross-platform asynchronous I/O **C library**, the foundation of Node.js, for systems developers.

## The problem
epoll, kqueue and IOCP have different APIs.
Writing portable asynchronous code by hand is fragile.

## What it actually does
Provides an event loop with asynchronous TCP and UDP sockets, DNS and files.
Adds child processes, signals, IPC, TTY, thread pool and synchronization.
Keeps a stable ABI within a major version. Used by uvloop and Julia.

## How it is wired
```mermaid
flowchart TD
  A["Application"] --> API["include/uv.h"]
  API --> C["uv-common.c"]
  C --> U["unix/loop.c"]
  C --> W["win/core.c"]
  U --> K["Noyau"]
  W --> K
```

## Trying it
```bash
cmake -B build -DBUILD_TESTING=ON
cmake --build build
(cd build && ctest -C Debug --output-on-failure)
```

## Cost and gotchas
Free, but C compilation; CMake only on Windows.
The `-fno-strict-aliasing` flag is recommended.

## What it is not
Not an HTTP server nor a runtime.
The C API requires managing the memory of handles.

## Alternatives
No alternative named in the README.

## For you
Worth watching: the block under uvloop that you may meet in Python, not a tool to handle directly.
