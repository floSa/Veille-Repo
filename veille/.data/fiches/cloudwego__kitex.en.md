# cloudwego/kitex

> **Go RPC framework for microservices, with Thrift, Protobuf and gRPC.**

## The problem
Microservices need fast transport, discovery, load balancing and circuit breaking, tedious to assemble.

## What it actually does
Provides RPC client and server on the Netpoll network library, several protocols and streaming modes, service governance (retry, rate limiting, tracing) and a code generator.

## How it is wired
```mermaid
flowchart TD
  client["client"] --> lb["pkg/loadbalance"]
  client --> info["pkg/rpcinfo"]
  client --> remote["pkg/remote"]
  server["server"] --> remote
  generic["pkg/generic"] --> remote
  tool["tool/cmd"] --> generic
```

## Trying it
No command documented in the README: see Getting Started and kitex-examples.

## Cost and gotchas
Free, Apache-2.0. Needs Go. Extensions often come from kitex-contrib. One-way mode only applies to Thrift.

## What it is not
Neither an HTTP framework nor a service mesh. The announced gains have to be measured in your context.

## Alternatives
No alternative named in the README.

## For you
Skip: a Python ML stack will rely on gRPC or HTTP, not on a Go framework.
