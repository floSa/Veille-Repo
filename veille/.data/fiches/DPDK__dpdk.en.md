# DPDK/dpdk

> **Libraries and drivers** for fast network packet processing, for Linux and FreeBSD systems developers.

## The problem
The kernel network stack limits the packet throughput of network-intensive applications.

## What it actually does
Provides user-space libraries and drivers.
`lib/ethdev` exposes network ports, `drivers/net` the cards, and `lib/eal` abstracts the environment.
Built with Meson, tested by `app/test` and `dts`.
Supports several processor architectures.

## How it is wired
```mermaid
flowchart TD
  MES["meson.build"] --> EAL["lib/eal"]
  PMD["app/test-pmd"] --> ETH["lib/ethdev"]
  EXS["examples/ l3fwd"] --> ETH
  ETH --> DNET["drivers/net"]
  EAL --> DBUS["drivers/bus"]
  DBUS --> DNET
```

## Trying it
No command documented in the README; see the `doc` folder.

## Cost and gotchas
You have to compile and have supported network hardware.
GitHub detects no licence; the README states BSD-3-Clause for the core and GPL-2.0 for the kernel components.

## What it is not
Not a ready-to-use application, nor a complete TCP/IP stack as described here.
The README is too short to judge how easy it is to get started.

## Alternatives
No alternative named in the README.

## For you
Skip it: low-level packet processing, relevant only if you manage a cluster's networking yourself.
