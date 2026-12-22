# 6Kmfi6HP/EDtunnel

> A **VLESS and Trojan proxy** deployed on Cloudflare Workers or Pages, for individuals.

## The problem
Getting a personal network relay without renting or administering a server.

## What it actually does
Builds the configuration of each request from the environment and the URL.
Serves the configuration and subscription pages, or handles VLESS and Trojan WebSocket connections.
Relays via SOCKS5, HTTP or an outbound VLESS, with rotation and automatic failover.
A lightweight VLESS snippet variant is provided.

## How it is wired
```mermaid
flowchart TD
  W["index.js"] --> R["main.js"]
  R --> H["http.js"]
  R --> S["subscription.js"]
  R --> WS["websocket.js"]
  WS --> V["vless.js"]
  WS --> TR["trojan.js"]
  WS --> TCP["tcp.js"]
  TCP --> SK["socks5.js"]
```

## Trying it
```bash
# Aucune commande : cloner le dépôt et le déployer sur Cloudflare Pages,
# ou copier _worker.js dans un Worker, puis définir UUID.
```

## Cost and gotchas
A Cloudflare account is required, subject to its quotas and terms of use.
The automatic subscription link points to a third-party domain; proxies passed in the URL expose their credentials.

## What it is not
Not a full VPN or a guarantee of anonymity.
The legality of such a relay depends on the country and the network you use it from.

## Alternatives
No alternative named in the README.

## For you
Skip it: unrelated to data, and exposing a Cloudflare account to this kind of use is a needless risk.
