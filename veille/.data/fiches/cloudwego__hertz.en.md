# cloudwego/hertz

> **A Go HTTP framework** for building microservices, from ByteDance.

## The problem
High-traffic Go microservices run into the performance and customisation limits of common frameworks.
Adapting the protocol or network layer is hard there.

## What it actually does
`hertz.go` creates the `pkg/route` engine, which routes by tree and hands requests to the HTTP/1 server.
The network layer can be swapped between Netpoll (default) and the standard library.
The `hz` tool generates the project code; extensions cover authentication, metrics, service discovery, WebSocket and HTTP2.

## How it is wired
```mermaid
flowchart TD
  hz["pkg/app/server/hertz.go"] --> eng["pkg/route/engine.go"]
  eng --> tree["pkg/route/tree.go"]
  eng --> h1["pkg/protocol/http1/server.go"]
  eng --> np["pkg/network/netpoll/transport.go"]
  eng --> std["pkg/network/standard/transport.go"]
  cli["cmd/hz/main.go"] --> gen["cmd/hz/generator/router.go"]
```

## Trying it
No command in the README; the example code is in the Hertz-Examples repository.

## Cost and gotchas
Free; requires Go. The performance figures are relative, as the README itself acknowledges.
Several features depend on separate community extensions (`hertz-contrib`).

## What it is not
It is neither an API gateway nor an inference server.
The open-sourced part covers only the capabilities judged stable.

## Alternatives
The README cites gin, echo and fasthttp as inspirations; it does not present them as detailed alternatives.

## For you
Skip if your AI service is in Python: it is only of interest for Go microservices.
