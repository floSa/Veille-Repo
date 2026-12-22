# lance0/ttl

> **Continuous traceroute with diagnostics**, in the terminal, for people debugging a network problem.

## The problem
A one-off traceroute shows neither intermittent loss, nor an MTU black hole in a VPN, nor flapping routing.

## What it actually does
Probes one or more targets continuously and tracks loss, latency and jitter per hop. Flags NAT, MTU, ECMP paths, ICMP rate limiting, unstable routes, ASNs and exchange points. TUI or headless mode: JSON, CSV, report, Prometheus metrics.

## How it is wired
```mermaid
flowchart TD
  M["src/main.rs"] --> E["src/trace/engine.rs"]
  E --> P["src/probe/"]
  P --> R["src/trace/receiver.rs"]
  R --> S["src/state/session.rs"]
  L["src/lookup/"] --> S
  S --> T["src/tui"]
  S --> MX["src/metrics.rs"]
```

## Trying it
```bash
brew install ttl
sudo setcap cap_net_raw+ep "$(command -v ttl)"
ttl 8.8.8.8
ttl 1.1.1.1 -c 100 --report
```

## Cost and gotchas
Free. Requires raw sockets: `CAP_NET_RAW` on Linux, `sudo` on macOS and BSD. `cargo install` requires Rust 1.88 or later. Review the install script before running it.

## What it is not
Not a port scanner nor a full monitoring tool. The flags are heuristics to confirm. Enrichment queries external sources.

## Alternatives
- Trippy: another terminal traceroute, compared in the documentation.
- MTR: the classic tool.
- NextTrace: also compared.

## For you
Adopt it to diagnose a slow transfer or an unstable API call: one binary, usable JSON output and Prometheus metrics.
