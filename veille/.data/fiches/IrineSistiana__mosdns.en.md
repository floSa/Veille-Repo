# IrineSistiana/mosdns

> **A programmable DNS server in Go**, assembled from plugins, for network administrators.

## The problem
A conventional resolver handles fine-grained query filtering and routing rules poorly. The README does not state this.

## What it actually does
Based on the code: UDP, TCP, DoH and QUIC servers, a plugin-based rule chain, cache, then forwarding to upstream resolvers.
The README, in Chinese, points to the wiki, the releases and a Docker image.

## How it is wired
```mermaid
flowchart TD
  MA["main.go"] --> CM["coremain/run.go"]
  CM --> UDP["udp_server et tcp_server"]
  UDP --> ENT["entry_handler.go"]
  ENT --> SEQ["sequence/sequence.go"]
  SEQ --> CA["cache/cache.go"]
  SEQ --> FW["forward/forward.go"]
  FW --> UP["pkg/upstream"]
```

## Trying it
No documented commands in the README.

## Cost and gotchas
Free, precompiled binary or Docker image. The configuration is only described in the wiki, in Chinese according to the README. GPL-3.0 license.

## What it is not
Not a turnkey blocker: all behavior depends on the configuration you have to write. The README does not allow its limits to be judged.

## Alternatives
None named in the README.

## For you
Skip it unless you have a specific network need: programmable DNS touches neither data nor MLOps, and the documentation is in Chinese.
