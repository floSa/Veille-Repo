# xvzc/SpoofDPI

> **Local proxy** that bypasses the packet inspection used to censor websites.

## The problem
Some networks censor websites by inspecting the start of TLS connections.

## What it actually does
Runs an HTTP or SOCKS5 proxy, or a TUN interface.
Applies rules and a DNS resolver to each connection.
Fragments the TLS handshake to fool the inspection.
Available on desktop, not on iOS or Android.

## How it is wired
```mermaid
flowchart TD
  MAIN["cmd/spoofdpi/main.go"] --> CONF["config/load.go"]
  MAIN --> HTTP["handler_https.go"]
  MAIN --> SOCKS["handler_connect.go"]
  HTTP --> RULE["rule/set.go"]
  RULE --> DNS["dns/resolver.go"]
  HTTP --> DES["desync/tls.go"]
  DES --> PKT["packet/tcp_writer.go"]
```

## Trying it
No command documented in the README, which refers to the official documentation.

## Cost and gotchas
Free. Download only from GitHub or official package managers, as copies may be malicious. Bypassing a filter may break the law or your network's rules.

## What it is not
It is not a VPN: no anonymity and no added encryption.

## Alternatives
- dilluti0n/DPIBreak: kernel-level bypass on Linux and Windows.
- GoodbyeDPI and Green Tunnel: cited as inspirations.

## For you
Skip it: no data or AI use, and risky on a corporate network.
