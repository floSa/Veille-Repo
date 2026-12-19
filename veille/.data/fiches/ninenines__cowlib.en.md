# ninenines/cowlib

> Erlang library for parsing and building HTTP/1.1, HTTP/2, HTTP/3 and WebSocket messages.

## The problem
Erlang web servers need reliable low-level building blocks to read and write web protocols.

## What it actually does
Provides HTTP/1 parsing modules, HTTP/2 and HTTP/3 state machines, HPACK and QPACK compression, as well as headers, cookies, WebSocket and multipart. It favours completeness over speed: no value is ignored. It is the building block underneath Cowboy.

## How it is wired

```mermaid
flowchart TD
  A["cow_http.erl"] --> B["cow_http_hd.erl"]
  C["cow_http2.erl"] --> D["cow_http2_machine.erl"]
  D --> E["cow_hpack.erl"]
  F["cow_http3.erl"] --> G["cow_qpack.erl"]
  A --> H["cow_ws.erl"]
```

## Trying it
```bash
make docs
make install-docs
```

## Cost and gotchas
Free, ISC licence. Requires an Erlang toolchain (not listed in the prerequisites). Supported through one person's sponsorship.

## What it is not
Not a web server: it is a component. It is not optimised for speed.

## Alternatives
No alternative named.

## For you
Ignore: an Erlang web-protocol building block, useful only if you develop on Cowboy or Erlang.
