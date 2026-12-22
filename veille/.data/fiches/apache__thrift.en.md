# apache/thrift

> **Multi-language RPC stack** that generates clients and servers from an interface file.

## The problem
Making services written in different languages talk to each other requires rewriting serialization and transport.

## What it actually does
The C++ compiler reads a `.thrift` file and generates the code.
The `lib/` libraries handle transport, serialization and processing, for 28 announced languages.
Compatibility between old and new versions is provided for.
Cross-tests check interoperability.

## How it is wired
```mermaid
flowchart TD
  idl["tutorial.thrift"] --> comp["compiler/cpp"]
  comp --> py["lib/py"]
  comp --> java["lib/java"]
  comp --> cpp["lib/cpp"]
  comp --> go["lib/go"]
  test["test/"] --> cpp
```

## Trying it
```bash
./bootstrap.sh
./configure
make
make -k check
choco install thrift
```

## Cost and gotchas
Free, Apache-2.0. The build depends on Boost and per-language tools; `make install` requires administrator rights.
Java, Ruby and PHP are installed separately.

## What it is not
Not a service mesh nor an authentication solution.
No fixed release schedule.

## Alternatives
Protocol Buffers is cited as inspiration, with no repository link.

## For you
Worth knowing for talking to data systems that already use it; for a new project, compare with gRPC before choosing.
