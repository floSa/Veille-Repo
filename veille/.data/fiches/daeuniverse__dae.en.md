# daeuniverse/dae

> **Linux transparent proxy** using eBPF to separate direct traffic from relayed traffic.

## The problem
A classic transparent proxy routes all traffic through the application, even traffic that should go out directly. That costs resources.

## What it actually does
Intercepts packets with eBPF programs in the kernel and lets direct traffic through without going through the proxy. Splits by process, MAC address, or inverted rules. Automatically picks the best node by latency, and handles advanced DNS resolution.

## How it is wired
```mermaid
flowchart TD
  MAIN["main.go"] --> CMD["cmd/cmd.go"]
  CMD --> CFG["config et pkg/config_parser"]
  CMD --> CTRL["control plane"]
  CTRL --> KERN["control/kern/tproxy.c eBPF"]
  CTRL --> ROUT["component/routing"]
  CTRL --> DNS["component/dns"]
  ROUT --> OUT["component/outbound"]
```

## Trying it
No command documented in the README, which points to the quick start guide.

## Cost and gotchas
Free, but you need a relay server of your own or rented. Real direct traffic requires IP forwarding. If a UDP server runs on the same machine, a `must_direct` rule is needed.

## What it is not
It is neither a VPN nor a node provider. It only works on Linux, and configuring routing and DNS requires understanding networking.

## Alternatives
None named as a replacement; the README says it succeeds v2rayA.

## For you
No link with a data or AI job: it is personal network infrastructure, to leave alone unless you have a precise routing need.
