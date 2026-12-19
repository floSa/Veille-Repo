# ninenines/cowboy

> Small, fast Erlang/OTP HTTP server, with routing, REST and WebSocket, for Erlang developers.

## The problem
Serving HTTP from an Erlang application calls for a complete stack that is lightweight and low on memory.

## What it actually does
According to the code, clear or TLS listeners speak HTTP/1.1, HTTP/2 or HTTP/3. Each request goes through the stream chain and the router, then reaches a plain, REST or WebSocket handler. It relies on Ranch for connections.

## How it is wired
```mermaid
flowchart TD
  A["cowboy.erl"] --> B["cowboy_clear / cowboy_tls"]
  B --> C["cowboy_http / http2 / http3"]
  C --> D["cowboy_stream"]
  D --> E["cowboy_router"]
  E --> F["cowboy_handler"]
  F --> G["cowboy_rest / cowboy_websocket"]
```

## Trying it
```bash
make docs
make install-docs
```

## Cost and gotchas
Free. Requires Erlang/OTP (missing from the prerequisites list) and make. The README describes no start command: everything goes through the online guide.

## What it is not
Not a full web framework: an HTTP server to embed in an Erlang application. The README documents no command line.

## Alternatives
No alternative named in the README.

## For you
Ignore: without an Erlang project, it has no use in data, AI or MLOps.
