# matthart1983/netwatch

> Network diagnostics terminal: per-process connections, per-hop latency, decoded packets, for admins and developers.

## The problem
Finding out which process talks to which machine, and why the network is slow, means juggling ss, traceroute, tcpdump and Wireshark.

## What it actually does
A single binary with no configuration. Ten tabs: dashboard, connections with processes, interfaces, decoded packets with TLS decryption via SSLKEYLOGFILE, topology, timeline, processes, diagnosis ranked by cause, traffic output. A daemon mode exposes Prometheus metrics on 127.0.0.1:9464.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A[Collecteurs] --> B[Interface terminal]
  A --> C[Mode daemon]
  C --> D[Métriques Prometheus]
  A --> E[Diagnose 30 règles]
  E --> F[report.md]
```

## Trying it
```bash
brew install netwatch
cargo install netwatch-tui
netwatch --demo
netwatch doctor
netwatch diagnose run --budget 30s
```

## Cost and gotchas
Free. Packet capture requires elevated rights (Linux capabilities or root, Npcap on Windows); the sandbox as root is limited. Rust is needed only to compile. Remote mode and AI Insights are experimental.

## What it is not
Not a centralized monitoring system: it is a per-machine tool. Export to a remote backend has an unstable format.

## Alternatives
No alternative cited in the README (syswatch, diskwatch, kernwatch and essh are neighbouring tools by the same author).

## For you
Worth watching: useful for debugging a training node or a pod that talks too much, and the Prometheus export fits into MLOps, but the tool is maintained by a single person and dates from February 2026.
