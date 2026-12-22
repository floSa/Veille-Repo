# PlatformLab/HomaModule

> **Linux kernel module implementing the Homa transport protocol for data centers.**

## The problem
TCP handles the tail latency of small messages poorly in a loaded data center network.
Short requests wait behind large ones.

## What it actually does
It exposes Homa sockets, with an API different from TCP, and handles sending, receiving and credits (grants).
It provides benchmarking tools such as `cp_node` and `cp_bench`, and metrics in `/proc/net/homa_metrics`.
The author reports 99th percentile latency better than TCP on its workloads. An integration into the Linux kernel is under way.

## How it is wired
```mermaid
flowchart TD
  PL["homa_plumbing.c"] --> SK["homa_sock.c"]
  SK --> RPC["homa_rpc.c"]
  RPC --> OUT["homa_outgoing.c"]
  RPC --> INC["homa_incoming.c"]
  INC --> GR["homa_grant.c"]
  OUT --> QD["homa_qdisc.c"]
  UT["util/cp_node.cc"] --> PL
```

## Trying it
Installation is described in `INSTALL.md`. Commands quoted by the README:
```bash
cp_node server
cp_node client
cp_bench -n 10 -w w4 -b 20 -B homa_vs_tcp
```

## Cost and gotchas
A module to compile for a specific kernel (6.17.8 tested), on several machines for a realistic test.
The API still changes; incast handling is missing.

## What it is not
Not a transparent replacement for TCP: applications must be adapted.
No license declared in the catalog, which blocks reuse.

## Alternatives
None named in the README.

## For you
Keep an eye on it if you care about training cluster networking: the idea is relevant, but its use remains research.
