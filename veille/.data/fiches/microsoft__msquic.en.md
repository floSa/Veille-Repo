# microsoft/msquic

> Microsoft's cross-platform **C implementation of QUIC**, for clients and servers.

## The problem
TCP with TLS suffers from blocking between streams, slow connection setup and address changes.

## What it actually does
Parallel reliable or unreliable streams, 0-RTT, TLS 1.3, connection migration, asynchronous IO and kernel bypass via XDP. C API, C++ wrappers, Rust and C# layers.

## How it is wired
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> C["src/core"]
  C --> P["src/platform"]
  C --> G["src/generated"]
  C --> T["src/tools"]
  PL["src/plugins"] --> G
  A["docs/API.md"] --> C
```

## Trying it
No command documented in the README: see the build documents and the getting started guide.

## Cost and gotchas
CMake build; supported platforms and versions are described in the documentation.

## What it is not
Not a turnkey HTTP/3 server: it is the transport layer.

## Alternatives
No alternative named in the README.

## For you
Ignore: a low-level networking brick, off topic unless you need a custom transfer protocol.
