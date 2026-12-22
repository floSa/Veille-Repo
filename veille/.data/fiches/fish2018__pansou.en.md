# fish2018/pansou

> **Search API** for cloud drive links through Telegram channels and plugins.

## The problem
Share links are scattered across Telegram channels and sites, often expired.
Looking for them one by one is slow.

## What it actually does
A Go API runs the search in parallel across Telegram channels and enabled plugins, then ranks and sorts the links by drive type (Baidu, Quark, magnet, etc.).
A two-level cache (memory and disk) speeds up repeated queries.
A separate route checks whether a share link is still valid. JWT authentication is optional.

## How it is wired
```mermaid
flowchart TD
  R["router.go"] --> H["handler.go"]
  R --> C["check_handler.go"]
  H --> S["search_service.go"]
  S --> P["plugin.go"]
  S --> T{{"canaux Telegram"}}
  S --> K[("cache à deux niveaux")]
  C --> CS["check_service.go"]
```

## Trying it
```bash
docker run -d --name pansou -p 8888:8888 ghcr.io/fish2018/pansou:latest
curl "http://localhost:8888/api/search?kw=速度与激情&res=merge&src=tg"
```

## Cost and gotchas
Free. Plugins must be enabled explicitly; a SOCKS5 proxy may be needed to reach Telegram. Building from source: Go 1.18+. Change the example credentials before any exposure.

## What it is not
It is not a file host: it aggregates links published by third parties, whose legality is not checked.
The documentation is in Chinese.

## Alternatives
None named in the README.

## For you
Ignore it: a link aggregator unrelated to data or MLOps, with a legal risk on the content.
