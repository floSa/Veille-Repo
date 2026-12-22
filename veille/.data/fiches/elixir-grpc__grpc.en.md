# elixir-grpc/grpc

> **gRPC implementation for Elixir**, client and server, with a unified stream API.

## The problem
Speaking gRPC from Elixir requires codecs, HTTP/2 transport and stream handling. Errors in the middle of a stream are delicate.

## What it actually does
Unary and streaming RPCs in all three directions, interceptors, TLS, compression, reflection and HTTP transcoding. All server calls go through `GRPC.Stream`. The client uses Gun or Mint, with optional pooling and reconnection.

## How it is wired
```mermaid
flowchart TD
  C["client/connection.ex"] --> G["adapters/gun.ex"]
  C --> P["client/pool.ex"]
  G --> H["transport/http2.ex"]
  E["endpoint.ex"] --> S["server.ex"]
  S --> CW["adapters/cowboy.ex"]
  CW --> H
```

## Trying it
```bash
protoc --elixir_out=plugins=grpc:./lib -I./priv/protos helloworld.proto
```
Then add `{:grpc, "~> 0.11"}` and `{:grpc_server, "~> 0.11"}` to the dependencies in `mix.exs`.

## Cost and gotchas
You need Elixir and `protoc`. The server requires the `:grpc_server` dependency, the client `:grpc`. The old `send_reply/2` API is deprecated. On Mint reconnection, in-flight requests fail and are not replayed.

## What it is not
Not a standalone code generator or a gateway for other languages. The version numbers in the README should be checked on Hex before use.

## Alternatives
No alternative named in the README.

## For you
Skip it unless you have a service in Elixir: a data or MLOps profile will more often serve its models from another stack.
