# ninenines/gun

> HTTP/1.1, HTTP/2 and WebSocket client for Erlang, for developers of Erlang and Elixir services.

## The problem
An Erlang service needs an HTTP client with a persistent, supervised connection that works with proxies.

## What it actually does
`src/gun.erl` manages the connection over TCP or TLS and delegates to the `gun_http`, `gun_http2`, `gun_ws` and `gun_socks` modules. The connection stays open and reopens as soon as the server closes it. Everything is supervised automatically. Socks and HTTP proxy chaining.

## How it is wired
```mermaid
flowchart TD
  A["src/gun_app.erl"] --> B["src/gun_sup.erl"]
  B --> C["src/gun_conns_sup.erl"]
  C --> D["src/gun.erl"]
  D --> E["src/gun_tls.erl"]
  D --> F["src/gun_http2.erl"]
  D --> G["src/gun_ws.erl"]
```

## Trying it
```bash
make docs
make install-docs
```

## Cost and gotchas
Free. Requires an Erlang environment, not listed among the prerequisites. The README gives no command for installing it in a project: see the online guide.

## What it is not
Not a synchronous "request then response" client: it keeps a permanent connection and works by messages. Not for Python nor for data work.

## Alternatives
No alternative named in the README.

## For you
Ignore: an excellent Erlang library, but outside your data / AI / MLOps ecosystem.
