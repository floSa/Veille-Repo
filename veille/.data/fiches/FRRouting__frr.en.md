# FRRouting/frr

> **Suite of IPv4 and IPv6 routing daemons** for Linux and BSD, aimed at network operators.

## The problem
Doing dynamic routing on servers without proprietary routers requires an implementation of the protocols.

## What it actually does
Implements BGP, OSPF, RIP, IS-IS, PIM, LDP, BFD, Babel, VRRP and others; EIGRP and NHRP are in alpha.
The `mgmtd` daemon applies a YANG configuration, but not all daemons have migrated.
`vtysh` provides a unified CLI.
APT and RPM packages available.

## How it is wired
Simplified diagram based on the one provided.
```mermaid
flowchart TD
  OP["Opérateur"] --> VT["vtysh.c"]
  OP --> MG["mgmtd"]
  MG --> NB["northbound.c"]
  NB --> BGP["bgpd"]
  NB --> OSPF["ospfd"]
  ZEB["zebra"] --> KER["Noyau"]
```

## Trying it
No install command in the README; see the documentation.

## Cost and gotchas
Free, under GPLv2+ according to the README.
Not all features are available on every platform; 1,059 open issues.

## What it is not
Not a complete piece of network equipment or a monitoring tool.
Centralised configuration is still being developed.

## Alternatives
No alternative named in the README.

## For you
Skip: pure network infrastructure, useful only if you run a cluster's routing yourself.
