# valyala/fasthttp

> **HTTP implementation in Go** for servers and clients handling thousands of small requests.

## The problem
`net/http` allocates on every request, which weighs under very heavy load.

## What it actually does
Server and client that reuse requests, responses and goroutines through a worker pool.
Includes prefork, reuseport, static files and compression.
The authors claim up to 6 times faster on the server side according to their own benchmarks.

## How it is wired
```mermaid
flowchart TD
  P["prefork.go"] --> S["server.go"]
  S --> W["workerpool.go"]
  S --> H["http.go"]
  C["client.go"] --> H
  C --> D["tcpdialer.go"]
  H --> E["header.go et uri.go"]
  Z["compress.go"] --> H
```

## Trying it
```bash
go get -u github.com/valyala/fasthttp
```

## Cost and gotchas
API differs from `net/http`. Never keep a reference to `RequestCtx` after the handler returns, otherwise you get a data race.
The zero-allocation conversions use `unsafe`.

## What it is not
Not a drop-in replacement: the authors recommend `net/http` in most cases.
No built-in router.

## Alternatives
- net/http: simpler and covers more cases.
- Fiber: Express-style framework built on fasthttp.

## For you
Worth watching: only if a Go inference service saturates on the HTTP layer, which is rare compared with the cost of the model.
