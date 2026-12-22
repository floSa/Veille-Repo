# grpc/grpc-swift

> **gRPC 1.x implementation in Swift**, for maintaining existing clients and servers.

## The problem
Writing the gRPC transport and the stubs from .proto files by hand is tedious.

## What it actually does
Generates clients and service providers with protoc-gen-grpc-swift.
Provides a client runtime with a connection pool and an HTTP/2 server.
Version 1 is in maintenance: bug and security fixes only.

## How it is wired
```mermaid
flowchart TD
  PR["Protos echo.proto"] --> PG["protoc-gen-grpc-swift"]
  PG --> CA["ClientCalls"]
  PG --> HD["CallHandlers"]
  CC["ClientConnection.swift"] --> CP["GRPCChannelPool.swift"]
  CP --> CA
  SV["Server.swift"] --> CD["HTTP2ToRawGRPCServerCodec.swift"]
  CD --> HD
```

## Trying it
No documented command in the README; the documentation is on Swift Package Index.

## Cost and gotchas
Free, Apache-2.0. The README table marks Swift 6.4 as not supported.

## What it is not
Not the current version: gRPC Swift 2 lives in another repository.
Not a ready-to-deploy server.

## Alternatives
grpc/grpc-swift-2: the current major version, to choose for any new project.

## For you
Skip: the maintenance branch of a Swift library, to be bypassed in favour of version 2.
