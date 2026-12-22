# Ysurac/openmptcprouter

> **Router firmware** that aggregates several internet connections and terminates them on a VPS.

## The problem
A single internet link limits throughput and service continuity.

## What it actually does
OpenWrt-based system that aggregates or fails over between fibre, DSL and 4G/5G using MPTCP.
Encrypted traffic to a VPS, with a dedicated public IP address.
MLVPN and Glorytun are also supported.

## How it is wired
```mermaid
flowchart TD
  O["Opérateur"] --> F["Firmware OMR"]
  F --> W["Liens WAN"]
  F --> M["MPTCP"]
  M --> T["Tunnel chiffré"]
  T --> V["VPS"]
```

## Trying it
```bash
gunzip omr-*.img.gz
dd bs=4M if=omr-*.img of=/dev/sdX conv=fsync
```

## Cost and gotchas
A VPS to pay for, plus the routing hardware.
`dd` on the wrong disk erases the data.

## What it is not
It is not a simple PC program: you have to dedicate a router.
The VPS-side script is in a separate repository.

## Alternatives
None named in the README.

## For you
Skip it unless you have a home networking need: nothing for a data or AI profile.
