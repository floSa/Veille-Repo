# LibreSpark/LibreTV

> **Self-hosted web application** aggregating video search and playback from configured third-party sources.

## The problem
Video-on-demand sources and IPTV lists are scattered.
You have to search site by site and compare quality yourself.

## What it actually does
Parallel server-side search on Apple CMS-type APIs, and grouping of identical titles.
HLS and HTTP-FLV playback, M3U lists with a programme guide, playback resume stored in the browser.
Proxy protected against SSRF, password access with rate limiting.

## How it is wired
```mermaid
flowchart TD
  H["src/app/page.tsx"] --> S["api/search/route.ts"]
  S --> C["lib/cms-parser.ts"]
  H --> W["watch/page.tsx"]
  W --> P["player-shell.tsx"]
  P --> X["api/proxy/route.ts"]
  X --> G["lib/ssrf.ts"]
  L["live/page.tsx"] --> T["api/live/stream/route.ts"]
```

## Trying it
```bash
echo "PASSWORD=your-password" > .env
docker compose pull && docker compose up -d
```

## Cost and gotchas
`PASSWORD` is mandatory. In production, HTTPS is necessary, otherwise the session cookie is rejected and the login appears to fail.
The AGPL-3.0 licence requires sharing the modifications of a networked service.

## What it is not
It neither provides nor hosts any video or channel: the legality of the content depends on the sources added.
TVBOX sources with a Spider engine are ignored.

## Alternatives
- LunaTV: Next.js aggregator with Redis or Upstash storage.
- WarHutTV: self-hosted aggregator in Go and React.

## For you
Skip: streaming leisure with a legal status that depends on the sources, with nothing to reuse for a data or MLOps job.
