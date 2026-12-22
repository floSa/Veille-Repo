# cloudflare/pingora

> **Rust framework** for building programmable proxies and network services, for infrastructure engineers.

## The problem
Proxies with fixed configuration adapt poorly to in-house logic.
Writing them in C or C++ exposes you to memory errors.

## What it actually does
Provides crates for HTTP/1 and 2, gRPC and websocket proxies, with a choice of TLS.
Customisable load balancing and failover, zero-downtime restart.
In-memory cache with locking and rate limiting in separate crates.

## How it is wired
```mermaid
flowchart TD
  C["Clients HTTP"] --> T["TLS"]
  T --> P["pingora-proxy"]
  P --> LB["pingora-load-balancing"]
  P --> L["pingora-limits"]
  P --> M["pingora-memory-cache"]
  LB --> O["Serveurs d'origine"]
```

## Trying it
No command documented in the README, which points to the quick start guide.

## Cost and gotchas
Rust 1.85 minimum, Clang and Perl 5 to compile. Linux is the main target, Windows is preliminary.
The integration of the cache with the proxy is experimental.

## What it is not
Not a proxy ready to configure: you have to write Rust.
The request volume quoted comes from the author's usage, not yours.

## Alternatives
No alternative named in the README.

## For you
Watch: relevant if you have to write a custom inference gateway in Rust, useless otherwise.
