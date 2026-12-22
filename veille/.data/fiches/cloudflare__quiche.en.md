# cloudflare/quiche

> **Rust implementation** of QUIC and HTTP/3, to be integrated into your own event loop.

## The problem
Writing QUIC and HTTP/3 yourself involves TLS, congestion control and connection state.
It is long work and a source of interoperability flaws.

## What it actually does
The application creates a `Config`, opens a connection, then passes packets to `recv` and `send`.
Sockets, timers and send pacing remain its responsibility.
An HTTP/3 module offers a higher-level API; a C API can be enabled with the `ffi` feature.
The repository also holds a Tokio layer, command-line clients and qlog tools.

## How it is wired
```mermaid
flowchart TD
  APP["apps/client.rs"] --> CONN["quiche/lib.rs connexion"]
  CONN --> TLS["tls/mod.rs"]
  CONN --> PKT["packet.rs"]
  CONN --> REC["recovery/mod.rs"]
  H3["h3/mod.rs"] --> CONN
  WK["tokio-quiche worker.rs"] --> CONN
```

## Trying it
```bash
git clone https://github.com/cloudflare/quiche
cargo build --examples
cargo run --bin quiche-client -- https://cloudflare-quic.com/
```

## Cost and gotchas
Free. You need Rust 1.88+ and `cmake` for BoringSSL, plus NASM on Windows.
Several stream and data limits are zero by default: set them or you will be blocked.

## What it is not
Not a ready-to-use web server: the supplied applications are not meant for production.
The library handles neither input/output nor the event loop.

## Alternatives
No alternative named in the README.

## For you
Skip, because it is low-level network plumbing that a data project consumes through an existing proxy or server.
