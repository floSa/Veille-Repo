# grpc/grpc

> **A multi-language remote procedure call framework, for connecting services.**

## The problem
Home-grown APIs between services and languages require serialization, contracts and stream handling by hand.

## What it actually does
A client calls a service registered on a server through a channel and receives a status and a response.
The repository contains the shared C++ core and the C++, Python, Ruby, PHP, C# and Objective-C bindings.
The EventEngine engine manages connections; security and authorization are added on top.

## How it is wired
```mermaid
flowchart TD
  C["channel.h"] --> CC["create_channel.h"]
  CC --> EE["event_engine.h"]
  EE --> P["posix_engine.cc"]
  SB["server_builder.h"] --> S["server.h"]
  S --> H["method_handler.h"]
  S --> Q["completion_queue.h"]
```

## Trying it
```bash
pip install grpcio
npm install @grpc/grpc-js
```

## Cost and gotchas
Free. Building the core from source is heavy; in Python, the package is enough.
Java, Go, Node and .NET have separate repositories.

## What it is not
Not a REST API directly usable by a browser: the web goes through grpc-web.
Neither a message bus nor a service mesh.

## Alternatives
- grpc-go: Go implementation, in its own repository.
- grpc-java: Java implementation.
- grpc-web: for browser clients.

## For you
Adopt it: it is a common building block of model serving and of exchanges between microservices, which is worth knowing how to read.
