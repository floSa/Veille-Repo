# chriskohlhoff/asio

> **C++ library** for asynchronous I/O and networking, for systems developers.

## The problem
Managing sockets, timers and threads yourself in C++ across several systems is long and fragile.

## What it actually does
The application starts asynchronous operations on sockets, resolvers, timers or files; an execution context schedules them and calls the handlers. Coroutines, channels and TLS streams are present. Version 1.38.2 announced.

## How it is wired
Simplified diagram based on the provided diagram.
```mermaid
flowchart TD
  APP["Application C++"] --> IO["sockets et timers"]
  IO --> CTX["execution_context"]
  CTX --> SCH["scheduler"]
  SCH --> REA["reactor"]
  REA --> OS["Système"]
  SSL["ssl stream"] --> IO
```

## Trying it
No command documented in the README, which refers to think-async.com and the bundled documentation.

## Cost and gotchas
Free. C++ compiler required, OpenSSL for TLS. License to read in the repository.

## What it is not
It is not a web server nor an HTTP framework. The README is only a version notice.

## Alternatives
None named in the README.

## For you
Low-level C++ building block, with no direct use for data or AI work in Python.
