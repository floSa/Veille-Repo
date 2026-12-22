# ninenines/ranch

> **A TCP connection acceptor pool for Erlang applications.**

## The problem
Accepting and limiting many TCP connections cleanly requires careful supervision.

## What it actually does
Manages listeners with a choice of transport and protocol.
Limits concurrent connections per pool.
Lets you upgrade the acceptor pool without closing open sockets.
Works on its own or embedded in another application.

## How it is wired
```mermaid
flowchart TD
  API["src/ranch.erl"] --> L["src/ranch_listener_sup.erl"]
  L --> A["src/ranch_acceptors_sup.erl"]
  L --> C["src/ranch_conns_sup.erl"]
  A --> W["src/ranch_acceptor.erl"]
  W --> T["src/ranch_transport.erl"]
  C --> P["src/ranch_protocol.erl"]
```

## Trying it
```bash
make docs
make install-docs
```

## Cost and gotchas
Requires an Erlang environment. Free; the author solicits sponsorship.

## What it is not
It is not an HTTP server: it only accepts connections, the protocol is yours to write.

## Alternatives
None named in the README.

## For you
Skip it outside the Erlang or Elixir ecosystem, since your model services go through other servers.
