# gdy666/lucky

> **Self-hosted network toolbox with a web interface: forwarding, DDNS, proxy, certificates.**

## The problem
Exposing services from a home network requires assembling port forwarding, dynamic DNS, reverse proxy and certificates.

## What it actually does
Forwards public IPv6 to internal IPv4, updates DNS at many providers, acts as a reverse proxy, punches through NAT with STUN, wakes machines, schedules tasks, manages ACME certificates and mounts storage. The back end is in Go, the interface in Vue.

## How it is wired
```mermaid
flowchart TD
  main["main.go"] --> cfg["config/config.go"]
  main --> web["web/web.go"]
  web --> vue["App.vue"]
  cfg --> pf["portforward.go"]
  cfg --> ddns["ddnscore.go"]
  cfg --> rp["reverseproxy.go"]
  safe["safe.go"] --> rp
```

## Trying it
```bash
docker run -d --name lucky --restart=always --net=host gdy666/lucky
docker run -d --name lucky --restart=always -p 16601:16601 gdy666/lucky
```

## Cost and gotchas
Interface on port 16601 with default username and password `666`: change them immediately. The README announces that the code is published only up to version 1.4.10.

## What it is not
Not open software in the usual sense: recent versions are closed, despite the repository's MIT license. The distributed versions are therefore not auditable.

## Alternatives
No alternative named in the README, apart from socat which it aimed to replace.

## For you
Skip it for professional use: a closed binary holding your network and certificates is a trust risk.
