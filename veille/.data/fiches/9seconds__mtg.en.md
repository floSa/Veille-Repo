# 9seconds/mtg

> An **MTProto proxy for Telegram**, for users of censored networks.

## The problem
In some countries, access to Telegram is blocked or detected.

## What it actually does
A proxy in Go that imitates the TLS traffic of a real site, redirects intruders to that site and rejects replays.
Blocklists, SOCKS5 chaining, Prometheus and statsd metrics; no user management.

## How it is wired
```mermaid
flowchart TD
  M["main.go"] --> P["mtglib/proxy.go"]
  P --> A["accept.go"]
  A --> TLS["internal/tls/fake"]
  TLS --> O["obfuscator.go"]
  O --> R["relay.go"]
  R --> DC["dc/telegram.go"]
```

## Trying it
```bash
docker pull nineseconds/mtg:2
docker run --rm nineseconds/mtg:2 generate-secret --hex google.com
mtg simple-run -n 1.1.1.1 -t 30s -a 512kib 127.0.0.1:3128 7hBO-dCS4EBzenlKbdLFxyNnb29nbGUuY29t
```

## Cost and gotchas
A public server to rent. The default blocklist rejects clients from the local network. The secret must stay private.

## What it is not
Not a VPN: only Telegram goes through. No adtag in version 2.

## Alternatives
- telemt: if you want the adtag.
- mtg-multi: if you want several secrets.

## For you
Skip it unless you need access to Telegram in a censored area; its Prometheus metrics do not make it a tool of your trade.
