# VueTorrent/VueTorrent

> **An alternative web interface for qBittorrent**, mobile-friendly.

## The problem
qBittorrent's original web interface is austere and awkward on a phone.

## What it actually does
Replaces the skin and relies on the qBittorrent web API: add, pause, file selection, search, charts.
Installs as a progressive web app.
An optional backend, under development, stores settings server-side.

## How it is wired
```mermaid
flowchart TD
  idx["index.html"] --> main["src/main.ts"]
  main --> app["src/App.vue"]
  app --> comp["src/components"]
  comp --> sto["src/stores"]
  sto --> api["API qBittorrent"]
  vite["vite.config.ts"] --> idx
```

## Trying it
```bash
npm install
npm start
docker-compose up -d
```

## Cost and gotchas
Free, GPL-3.0; requires a qBittorrent. In development, disabling Host header validation weakens a protection.
Installation is described in the wiki.

## What it is not
It is not a standalone torrent client.

## Alternatives
The README only names qBittorrent's classic interface, which remains compatible.

## For you
Skip: a skin for a download client, unrelated to data or AI.
