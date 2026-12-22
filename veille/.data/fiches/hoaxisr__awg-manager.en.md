# hoaxisr/awg-manager

> **Web interface for AmneziaWG and sing-box tunnels** for Keenetic routers.

## The problem
Configuring tunnels on these routers otherwise goes through the command line.

## What it actually does
Tunnel and peer management, speed test, traffic graphs, DNS routing.
A frontend embedded in a Go binary drives tunnels, sing-box and router.
An optional MCP server opens access to AI agents.

## How it is wired
```mermaid
flowchart TD
  FE["frontend/src"] --> CMD["cmd/awg-manager"]
  CMD --> API["internal/api"]
  API --> TUN["internal/tunnel"]
  API --> SB["internal/singbox"]
  API --> ND["internal/ndms"]
  TUN --> KM["kmod/amneziawg"]
```

## Trying it
```bash
opkg update && opkg upgrade
wget -qO- http://repo.hoaxisr.ru/install.sh | sh
opkg remove awg-manager
```

## Cost and gotchas
Keenetic router with Entware. The main script is downloaded over unencrypted HTTP.
The MCP key allows exporting the private keys of all tunnels.

## What it is not
It is not a product of Amnezia or SagerNet.
The author says it is in permanent beta.

## Alternatives
- amneziawg-installer: to set up an AmneziaWG server.
- docker-amneziawg: server as a Docker image.

## For you
Ignore without a Keenetic router; the MCP exposure remains a textbook case about the rights given to agents.
