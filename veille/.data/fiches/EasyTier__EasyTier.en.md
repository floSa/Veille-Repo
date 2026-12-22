# EasyTier/EasyTier

> Decentralised **virtual private network** in Rust, to link machines behind NATs.

## The problem
Reaching a server or GPU workstation behind a router requires a public IP or a central service.

## What it actually does
Every node is equal; it joins the network through any other node.
NAT traversal with relaying if peer-to-peer fails, subnet sharing, AES-GCM or WireGuard encryption.
Administration by command line, graphical interface or web console.

## How it is wired
```mermaid
flowchart TD
  CLI["easytier-cli et easytier-core"] --> CORE["easytier/"]
  GUI["easytier-gui"] --> CORE
  WEB["easytier-web"] --> CORE
  MOB["tauri-plugin-vpnservice"] --> CORE
  CORE --> WG["portail WireGuard"]
```

## Trying it
```bash
cargo install --git https://github.com/EasyTier/EasyTier.git easytier
sudo easytier-core -i 10.144.144.1
easytier-cli peer
```

## Cost and gotchas
Administrator rights required. The free shared nodes relay traffic and are run by the community. Choose a strong network name and secret, not `abc`.

## What it is not
Not a VPN for anonymising browsing.
The README documents no security audit.

## Alternatives
ZeroTier: established global virtual network.
TailScale: simplified network configuration.

## For you
Watch it: handy for reaching a remote GPU machine, to be compared with the alternatives before any professional use.
