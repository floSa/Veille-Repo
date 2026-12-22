# zeromq/libzmq

> **Asynchronous messaging core** that extends sockets, without a central broker.

## The problem
Raw sockets force you to rewrite queues, reconnection and distribution patterns.

## What it actually does
Offers asynchronous message queues with several patterns and subscription filtering.
Supports several transports behind the same interface.
The public API is in `include/zmq.h`.
Unstable DRAFT APIs exist alongside the stable ones.

## How it is wired
```mermaid
flowchart TD
  h["include/zmq.h"] --> src["src"]
  ext["external/wepoll, sha1"] --> src
  cmake["CMakeLists.txt"] --> src
  tests["tests"] --> h
  unit["unittests"] --> src
  perf["perf"] --> h
```

## Trying it
```bash
apt-get install libzmq3-dev
brew install zeromq
./vcpkg install zeromq
```

## Cost and gotchas
Free, MPL-2.0. The apt command in the README example targets Debian 9, which is old.
Avoid packages with DRAFT APIs in production.

## What it is not
Not a broker: no persistence or message recovery after shutdown.
Not a turnkey task queue.

## Alternatives
None cited in the README.

## For you
Worth knowing: an inter-process communication building block, relevant for distributing computations; for persistence, use a broker.
