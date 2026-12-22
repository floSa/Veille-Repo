# httpswift/swifter

> Small HTTP server engine written in Swift, with WebSockets.

## The problem
Embedding an HTTP server in a Swift application without a heavy framework.

## What it actually does
Routes declared in a few lines, file sharing, redirects, HTML and WebSockets.
In-house parser and router on sockets.

## How it is wired
```mermaid
flowchart TD
  H1["HttpServer.swift"] --> H2["HttpServerIO.swift"]
  H2 --> H3["HttpParser.swift"]
  H3 --> H4["HttpRouter.swift"]
  H4 --> R2["HttpResponse.swift"]
  H4 --> R3["Files.swift"]
  H4 --> R4["WebSockets.swift"]
```

## Trying it
```bash
docker run -d -p 9080:9080 -v `pwd`:/Swifter -w /Swifter --name Swifter swift bash -c "swift run"
```

## Cost and gotchas
Free, BSD-3-Clause. The 2.0 branch is experimental; last push in 2024.

## What it is not
Not a full web framework.
Security for public exposure is not documented.

## Alternatives
No alternative named in the README.

## For you
Ignore: Swift ecosystem, useless in a Python stack.
