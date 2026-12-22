# ucb-bar/constellation

> **A Chisel generator** of networks-on-chip, for designers of many-core SoCs.

## The problem
Connecting many cores and accelerators without deadlock requires a verified interconnect.

## What it actually does
Generates packet-switched, wormhole networks with virtual networks and credit-based flow control.
Handles arbitrary topologies and compiles deadlock-free routing tables.
Carries AXI-4 and TileLink, and integrates with Chipyard.

## How it is wired
```mermaid
flowchart TD
  A["build.sbt"] --> B["src/main"]
  C["scripts/install-espresso.sh"] --> D["espresso"]
  D --> B
  B --> E["src/test"]
  F["scripts/vis.py"] --> B
  G["docs/source"] --> H[".readthedocs.yaml"]
```

## Trying it
No command documented in the README; the documentation is at constellation.readthedocs.io.

## Cost and gotchas
Free. You need the Scala and Chisel toolchain, often within Chipyard.

## What it is not
It is not a software network: it is RTL generation.

## Alternatives
None named in the README.

## For you
Skip unless you do hardware architecture research, far from MLOps.
