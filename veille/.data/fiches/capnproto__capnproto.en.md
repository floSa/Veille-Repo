# capnproto/capnproto

> **Binary data interchange format and capability-based RPC, mainly in C++.**

## The problem
Encoding and decoding JSON or Protobuf messages costs time at high throughput.

## What it actually does
The KJ library provides async, I/O and HTTP. On top of it, capnp serialization, a compiler from `.capnp` files to C++ and a capability-based RPC.

## How it is wired
```mermaid
flowchart TD
  P["parser.c++"] --> CG["capnpc-c++.c++"]
  CG --> MSG["message.c++"]
  LAY["layout.c++"] --> MSG
  MSG --> SER["serialize.c++"]
  ASY["kj/async.c++"] --> RPC["rpc.c++"]
  RPC --> TP["rpc-twoparty.c++"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free. The branch shown is the v2 one, with possible API breaks; the stable one is `master`.

## What it is not
Not a human-readable format. The speed comparison in the README is a joke, not a measurement.

## Alternatives
Protocol Buffers is cited as a comparison, with no repository link.

## For you
Consider only for a very low latency C++ link; otherwise the usual formats have better tooling.
