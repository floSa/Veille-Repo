# axboe/liburing

> C library that simplifies the use of io_uring, Linux's asynchronous I/O.

## The problem
Using io_uring directly requires managing shared rings and low-level system calls.

## What it actually does
It creates and destroys the rings, prepares requests, submits them and reads completions. An FFI variant serves languages without `static inline` functions. The bulk of the repository is a regression test suite for the library and the kernel.

## How it is wired
```mermaid
flowchart TD
  H["liburing.h"] --> Q["queue.c"]
  H --> S["setup.c"]
  Q --> SY["syscall.c"]
  S --> SY
  SY --> A["arch/x86 et aarch64"]
  T["test"] --> H
```

## Trying it
```bash
./configure --cc=gcc --cxx=g++
make -j$(nproc)
sudo make install
```

## Cost and gotchas
Linux only, recent features tied to the kernel. The `memlock` limit may block on kernels 5.11 and earlier; the tests can crash an old kernel.

## What it is not
It is not a high-level wrapper nor portable outside Linux.

## Alternatives
None named in the README.

## For you
Skip: a system layer that your frameworks use or not on your behalf, rarely called directly.
