# quinn-rs/quinn

> **Implementation of the QUIC protocol** in async Rust, for network developers.

## The problem
Writing QUIC yourself, with multiplexed streams and encryption, is heavy and risky work.

## What it actually does
`quinn` provides the async API on tokio, `quinn-proto` the I/O-free state machine, `quinn-udp` the sockets.
Client and server, application datagrams, swappable cryptography based on rustls.
Clients validate certificates by default.

## How it is wired
```mermaid
flowchart TD
  ep["quinn/src/endpoint.rs"] --> pe["quinn-proto endpoint.rs"]
  conn["quinn/src/connection.rs"] --> pc["connection/mod.rs"]
  ep --> rt["runtime/tokio.rs"]
  rt --> udp["quinn-udp"]
  pc --> crypto["crypto/rustls.rs"]
  pc --> frame["frame.rs"]
```

## Trying it
```bash
cargo run --example server ./
cargo run --example client https://localhost:4433/Cargo.toml
```

## Cost and gotchas
Rust 1.80 minimum. High throughput may require enlarging UDP buffers, with elevated rights on Linux.

## What it is not
It is not an HTTP/3 server: it is the transport layer.
No C interface provided.

## Alternatives
None named in the README.

## For you
Skip unless you are writing a low-latency transfer service in Rust; in Python data work, this network level does not reach you.
