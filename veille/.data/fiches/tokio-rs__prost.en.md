# tokio-rs/prost

> **Protocol Buffers for Rust**, generating annotated structs from proto files.

## The problem
Exchanging Protobuf messages in Rust without manual code or unidiomatic types.

## What it actually does
`prost-build` generates code from proto2 and proto3, `prost-derive` implements the messages, the crate encodes and decodes; `no_std` support and annotation of existing types.

## How it is wired
```mermaid
flowchart TD
  CF["config.rs"] --> L["prost-build lib.rs"]
  L --> CG["code_generator.rs"]
  CG --> D["prost-derive lib.rs"]
  D --> M["message.rs"]
  M --> E["encoding.rs"]
  E --> V["varint.rs"]
```

## Trying it
```bash
nix develop
```
Dependency to declare in `Cargo.toml`: `prost = "0.14"`.

## Cost and gotchas
`protoc` must be installed. Rust 1.85 minimum. Enumerations are stored as `i32`.

## What it is not
No reflection or runtime descriptors, and not a gRPC client.

## Alternatives
No alternative named in the README.

## For you
Worth watching: useful if you write an inference service in Rust with Protobuf; nothing to do with it in Python alone.
