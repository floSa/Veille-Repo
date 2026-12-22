# Diniboy1123/usque

> **Cloudflare WARP client** in MASQUE mode, rewritten in Go, for a tunnel or local proxy.

## The problem
The official WARP client does not offer every desired mode, such as a simple proxy without root rights. You want a lightweight, scriptable tunnel.

## What it actually does
Registers a WARP account, enrols a key, then opens a Connect-IP tunnel (RFC 9484). Exposes it as SOCKS5, HTTP proxy, L4 TCP proxies, native TUN interface or port forwarding. Scripts can be run on connection and disconnection.

## How it is wired
```mermaid
flowchart TD
  M["main.go"] --> R["cmd/root.go"]
  R --> REG["cmd/register.go"]
  REG --> CF["api/cloudflare.go"]
  R --> S["cmd/socks.go"]
  S --> MQ["api/masque.go"]
  MQ --> T["api/tunnel.go"]
```

## Trying it
```bash
docker build -t usque:latest .
./usque register
./usque socks -b 127.0.0.1 -p 8080 -u myuser -w mypass
curl -x socks5://myuser:mypass@localhost:8080 https://cloudflare.com/cdn-cgi/trace
```

## Cost and gotchas
The proxies listen on `0.0.0.0` without authentication by default: bind to `127.0.0.1`. The configuration contains secrets. Building requires Go 1.26.3 or later. Only the Linux amd64 binary has been tested.

## What it is not
Not an official Cloudflare product. Not a stable library: the author advises against that use. Local SOCKS5 and HTTP traffic is not encrypted, and no route is set up in native mode.

## Alternatives
The official WARP client, cited in the README, implemented in Rust with quiche.

## For you
Watch: useful for sending a collection job out through a local proxy, but the project calls itself early and depends on a third-party service with no guarantee.
