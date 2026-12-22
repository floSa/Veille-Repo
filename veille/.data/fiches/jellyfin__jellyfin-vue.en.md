# jellyfin/jellyfin-vue

> **Alternative web client** in Vue.js for Jellyfin media servers.

## The problem
Some users want an interface other than Jellyfin's official web client.

## What it actually does
Vue pages go through stores and then a plugin that talks to the server's API.
There are Docker images, a deb package and a Tauri version. The client only connects to the server you specify.

## How it is wired
```mermaid
flowchart TD
  M["main.ts"] --> A["App.vue"]
  A --> P["pages"]
  P --> C["components"]
  C --> S["store"]
  S --> R["plugins/remote"]
  C --> U["ui-toolkit"]
```

## Trying it
No command documented in the README; a hosted instance and the wiki are offered.

## Cost and gotchas
You need a Jellyfin server; the hosted instance requires an HTTPS server behind a proxy.

## What it is not
It is not the planned replacement for Jellyfin Web and it is not complete.
There is no stable version.

## Alternatives
- Jellyfin Web: main client cited, to be preferred for daily use.

## For you
Skip, because it is an experimental media player client with no connection to data.
