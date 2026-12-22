# UdashFramework/udash-core

> **Scala.js framework** for writing web frontend and backend with shared types.

## The problem
Maintaining a JavaScript client and a Scala server separately makes models and interfaces diverge. Errors only show up at runtime.

## What it actually does
It compiles Scala to JavaScript and offers reactive data bindings, routing and internationalisation. A typed RPC, bidirectional over WebSocket, and typed REST connect client and server. Bootstrap components and a Giter8 template are included.

## How it is wired
```mermaid
flowchart TD
  macros["macros/src"] --> core["core/src : bindings et routing"]
  utils["utils/src"] --> core
  core --> rpc["rpc/src"]
  rpc --> rest["rest/src"]
  core --> boot["bootstrap4"]
  boot --> guide["guide : application"]
  rpc --> back["guide/backend"]
```

## Trying it
No command documented in the README, which only mentions a Giter8 template.

## Cost and gotchas
You need to know Scala and sbt, with a JVM on the server side. Apache-2.0 licence.

## What it is not
It is not a server framework: Udash imposes nothing on the backend implementation.

## Alternatives
None named in the README.

## For you
Skip unless the team already uses Scala: for a data interface, the gap with the Python ecosystem is too wide.
