# keleus/BewlyCat

> **Browser extension** that redesigns the Bilibili site interface, derived from BewlyBewly.

## The problem
The Bilibili interface lacks navigation and playback settings.

## What it actually does
Replaces the home page, search and top bar, adds shortcuts, recommendation filters, speed memory, volume levelling and favourites sorting.

## How it is wired
```mermaid
flowchart TD
  CS["contentScripts index.ts"] --> APP["App.vue"]
  APP --> H["Home.vue"]
  H --> V["VideoCard.vue"]
  V --> API["api.ts"]
  API --> BG["background index.ts"]
  CS --> P["inject index.ts"]
  P --> L["localLoudness.ts"]
```

## Trying it
No documented command: install from the Chrome, Edge or Firefox stores, or load `extension.zip`.

## Cost and gotchas
Free. Publication on the stores is sometimes delayed; the Bilibili API may change.

## What it is not
Not a Bilibili client: the author forbids any packaging as an application. Safari not supported.

## Alternatives
- BewlyBewly: the base project, without this fork's additions.

## For you
Skip: a comfort on a Chinese video site, no professional value.
