# TsukemonoGit/lumilumi

> **Nostr web client** in SvelteKit, available in English and Japanese, for users of the protocol.

## The problem
Reading and publishing on Nostr requires a client that handles relays and event types.

## What it actually does
Displays notes, NIP-23 articles, polls and places, with image sharing and a no-images mode.
Stores query the relays, an API route fetches OGP previews.
A service worker makes it a PWA.

## How it is wired
```mermaid
flowchart TD
  R["src/routes"] --> C["src/lib/components"]
  C --> NE["components/NostrElements"]
  NE --> S["src/lib/stores"]
  S --> F["src/lib/func"]
  C --> API["api/ogp"]
  SW["src/service-worker.ts"] --> R
```

## Trying it
No command documented.

## Cost and gotchas
Sharing from the system menu requires Edge on Windows or Chrome on Android; NIP-46 via Amber on Android.

## What it is not
Not a relay: it depends on existing relays.
Self-hosting is not documented.

## Alternatives
Not documented.

## For you
Skip: a social network client, of no interest for data or AI.
