# bol-van/zapret

> **Anti-censorship tool** that disrupts packet inspection, mainly on OpenWrt routers, with no third-party server.

## The problem
Internet providers block or throttle sites by inspecting traffic (DPI).

## What it actually does
Alters connections so the filter does not recognize the requests.
`nfqws` processes packets via NFQUEUE; `tpws` acts as a transparent TCP proxy.
Domain and address lists limit the processing, with `mdig` and `ip2net` to prepare them.
Targets Linux and OpenWrt, with FreeBSD, OpenBSD, Windows and partial macOS.

## How it is wired
```mermaid
flowchart TD
  NET["Trafic client"] --> FW["iptables / nftables"]
  FW --> NF["nfq/nfqws.c"]
  FW --> TP["tpws/tpws.c"]
  CF["config.default"] --> FW
  INIT["init.d"] --> NF
  MD["mdig"] --> CF
  IP["ip2net"] --> CF
```

## Trying it
No installation command in the README excerpt; it points to the quick start guide.

## Cost and gotchas
Free, but no declared license. Settings to adapt per provider, root rights. Circumventing filtering may be illegal or forbidden by your employer.

## What it is not
Not a VPN: it neither encrypts nor hides your address.
End-of-life version: fixes only, and ineffective against IP blocking.

## Alternatives
- zapret2: the current version announced by the author.

## For you
Skip, since the subject is circumventing network filtering, unrelated to data or MLOps, on an abandoned branch.
