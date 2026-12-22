# hyperium/tonic

> **Rust implementation of gRPC** over HTTP/2, with code generation, for asynchronous services.

## The problem
Exposing or consuming a gRPC service in Rust requires an HTTP/2 transport and a stub generator.

## What it actually does
Asynchronous gRPC client and server on hyper and tokio, with bidirectional streaming.
Generation from protobuf files relies on prost via `tonic-build`.
TLS through rustls, load balancing, metadata, authentication and health checking.
A new `grpc` core is in preparation, with breaking changes on the main branch.

## How it is wired
```mermaid
flowchart TD
  TB["tonic-build"] --> TN["tonic/src"]
  TH["tonic-health"] --> TN
  TR["tonic-reflection"] --> TN
  PG["protoc-gen-grpc-rust"] --> GR["grpc/src"]
  GT["grpc-rustls"] --> GR
  EX["examples"] --> TN
```

## Trying it
No command documented in the README: the helloworld and routeguide tutorials are linked.

## Cost and gotchas
Free. Rust 1.88 minimum and `protoc` for some APIs. For published code, follow the 0.14.x branch.

## What it is not
Neither a broker nor a service mesh.
The main branch is not the stable API.

## Alternatives
No alternative named in the README.

## For you
Watch: relevant only for a model service written in Rust, and the API is in transition.
