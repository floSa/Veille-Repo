# huilang-me/CF-Server-Monitor

> **Server monitoring dashboard hosted on Cloudflare Workers and D1.**

## The problem
Monitoring a few machines does not justify a metrics server to maintain.
Probes with remote commands widen the possible attack surface.

## What it actually does
Agents send CPU, GPU, memory, disk and network to a Worker.
The data goes into D1 and is broadcast live over WebSocket.
Offline and load alerts (Telegram, SMTP, webhook); no remote commands.

## How it is wired
```mermaid
flowchart TD
  ag["Agent"] --> idx["src/index.js"]
  idx --> upd["handlers/update.js"]
  upd --> db["D1"]
  upd --> do["MetricsBroadcaster.js"]
  upd --> notif["notification.js"]
  do --> front["Dashboard.vue"]
```

## Trying it
```bash
npm install
npx wrangler d1 create server-monitor-db
npm run dev
npm run deploy
```

## Cost and gotchas
Cloudflare and GitHub accounts; about 60 servers at 60 seconds on the free tier, according to the author.
Change the default password, which is `API_SECRET`.

## What it is not
It is not a remote administration tool.
Graph history is limited to 7 days.

## Alternatives
- CF-Server-Monitor-Pro: cited in the acknowledgments, without comparison.

## For you
Watch: a lightweight solution to keep an eye on the GPU load of a few machines, but young and carried by one person.
