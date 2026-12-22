# grpc/grpc-rust

> **Official gRPC repository for Rust**, hosting tonic and a new core in preparation.

## The problem
Speaking gRPC from Rust requires a client, server, TLS and code generation that are consistent with each other.

## What it actually does
`tonic` provides an HTTP/2 client and server with streaming, rustls TLS and load balancing.
`tonic-build` generates code from proto files; crates add health, reflection and types.
A new `grpc` implementation, with xDS, is being built alongside.
This README is identical to that of the hyperium/tonic entry: the same project under another path.

## How it is wired
```mermaid
flowchart TD
  TB["tonic-build"] --> TN["tonic/src"]
  PG["protoc-gen-grpc-rust"] --> GR["grpc/src"]
  GP["grpc-protobuf"] --> GR
  XD["tonic-xds et xds-client"] --> GR
  TW["tonic-web"] --> TN
  IN["interop"] --> TN
```

## Trying it
No documented command in the README; the examples are in the `examples` folder.

## Cost and gotchas
Free. Rust 1.88 minimum, `protoc` required for some APIs, breaking changes on the main branch.

## What it is not
Not a second project distinct from tonic.
The new core is not presented as finished.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it under this name, which is the address the project's links point to, if you serve models in Rust.
