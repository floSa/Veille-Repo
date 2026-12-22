# SoftEtherVPN/SoftEtherVPN

> **Multi-protocol VPN server and client, for administrators of remote or site-to-site networks.**

## The problem
Serving several VPN protocols usually forces you to maintain several pieces of software and to get around NAT and firewalls.

## What it actually does
A single server handles SSL-VPN, WireGuard, OpenVPN, IPsec, L2TP, MS-SSTP, L2TPv3 and EtherIP, at layer 2 or 3. Authentication by password, RADIUS or certificate, and a JSON-RPC administration API.

## How it is wired
```mermaid
flowchart TD
  BLD["CMakeLists.txt"] --> MAY["src/Mayaqua"]
  CED["src/Cedar"] --> MAY
  BIN["src/bin"] --> CED
  SYS["systemd"] --> BIN
  GEN["vpnserver-jsonrpc-codegen"] --> CLI["vpnserver-jsonrpc-clients"]
```

## Trying it
```bash
pkg install softether5
service softether_server start
```

## Cost and gotchas
Free. The main branch contains experimental code; a separate stable edition exists. Some Windows antivirus software may flag it wrongly.

## What it is not
Not a hosted VPN service: you operate the server. The HTML5 web console is announced as very limited.

## Alternatives
- SoftEtherVPN/SoftEtherVPN_Stable: preferable for stability, with fewer features.

## For you
Useful for linking compute machines behind firewalls, but it means taking on network administration.
