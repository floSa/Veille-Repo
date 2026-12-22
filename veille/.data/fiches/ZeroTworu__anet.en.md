# ZeroTworu/anet

> **Private VPN** in Rust with a home-made protocol, to link a circle of close people.

## The problem
Common VPNs are detectable and blocked on some networks, and prove fragile under heavy packet loss.

## What it actually does
Encrypted ASTP protocol (ChaCha20Poly1305 and X25519) with traffic close to random noise. Linux, Windows and Android clients on a shared core, QUIC, WebSocket or WebRTC transports, server, authentication and administration interface.

## How it is wired
```mermaid
flowchart TD
  CLI["anet-client-cli"] --> CORE["anet-client-core"]
  GUI["anet-client-gui"] --> CORE
  CORE --> QUIC["transport/quic.rs"]
  QUIC --> SERV["anet-server"]
  SERV --> AUTH["anet-auth"]
  WEB["anet-webui"] --> AUTH
  CORE --> PROTO["anet-common"]
```

## Trying it
```bash
make all
make cert
```

## Cost and gotchas
Free, but you need Rust and your own server. The third-party Docker image cited has not been verified by the author.

## What it is not
It is not a turnkey VPN service. The home-made protocol has no documented audit, and part of the documentation is AI-generated.

## Alternatives
None cited as a competitor in the README.

## For you
Skip it for professional use: an unaudited protocol should not protect sensitive data.
