# tsloughter/grpcbox

> **An Erlang library** for writing gRPC servers and clients over HTTP/2.

## The problem
Erlang has no native gRPC: you have to handle streams, code generation and load balancing.

## What it actually does
Handles unary calls and the three streaming modes.
Generates clients and behaviours from proto files.
Balances load, and offers interceptors, health checks and reflection.

## How it is wired
```mermaid
flowchart TD
  SU["grpcbox_sup.erl"] --> SS["grpcbox_services_sup.erl"]
  SS --> SK["grpcbox_socket.erl"]
  SK --> ST["grpcbox_stream.erl"]
  CL["grpcbox_client.erl"] --> CH["grpcbox_channel.erl"]
  CH --> SB["grpcbox_subchannel.erl"]
  SB --> ST
```

## Trying it
```bash
rebar3 as test shell
rebar3 grpc gen
rebar3 ct
```

## Cost and gotchas
Erlang and rebar3 required. The plugin imposes certain `gpb` options.
Interoperability tests require Go.

## What it is not
Not usable outside the Erlang/BEAM ecosystem according to the README.
Not a gRPC proxy or gateway.

## Alternatives
None cited in the README.

## For you
Skip: without an Erlang service there is nothing to get from it; in Python, gRPC is already covered.
