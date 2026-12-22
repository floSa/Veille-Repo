# ginuerzh/gost

> **Tunnel and proxy in Go** chaining several protocols, for network administrators.

## The problem
Relaying traffic through several proxies and protocols otherwise requires stacking separate tools.

## What it actually does
Listens on several ports in HTTP, SOCKS4/5, Shadowsocks and others, and relays to a chain of proxies.
Handles local and remote TCP and UDP port forwarding, and transparent proxying.
Channels can run over TLS, HTTP/2, QUIC, KCP, SSH or obfs4.
Bypass, authentication and DNS resolution rules apply.

## How it is wired
```mermaid
flowchart TD
  MN["cmd/gost/main.go"] --> RO["cmd/gost/route.go"]
  RO --> SV["server.go"]
  SV --> HA["handler.go"]
  HA --> CH["chain.go"]
  CH --> SE["selector.go"]
  HA --> AU["auth.go et bypass.go"]
```

## Trying it
```bash
docker run --rm ginuerzh/gost -V
brew install gost
gost -L=:8080
gost -L=:8080 -F=192.168.1.1:8081
```

## Cost and gotchas
Free. The README is in Chinese. Opening a proxy without authentication exposes it to everyone; check your employer's network policy.

## What it is not
Not the active project: it is in maintenance mode, replaced by go-gost/gost.
No new features will be added to it.

## Alternatives
- go-gost/gost: the official successor, where development happens.

## For you
Skip, as the repository is frozen in favour of go-gost/gost; for a simple forward to a compute server, SSH is enough.
