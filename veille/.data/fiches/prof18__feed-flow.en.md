# prof18/feed-flow

> **Cross-platform RSS reader** to follow your sources on mobile and desktop.

## The problem
Following many sources without an algorithm requires a reader synced across devices.

## What it actually does
Timeline, reading mode, offline, filters and blocked words.
Local storage, Dropbox, Google Drive, iCloud, FreshRSS, Miniflux or Feedbin.
OPML import and export.

## How it is wired
```mermaid
flowchart TD
  AND["androidApp"] --> SH["shared/"]
  DESK["desktopApp"] --> SH
  IOS["iosApp"] --> SH
  SH --> CORE["core/"]
  SH --> DB["database SQLDelight"]
  SH --> SY["feedSync/"]
```

## Trying it
No install command documented outside the stores. To build for Android:
```bash
cp config/dummy-google-services.json androidApp/src/debug/google-services.json
cp config/dummy-google-services.json androidApp/src/release/google-services.json
```

## Cost and gotchas
Free app to install. Building requires keys for the cloud syncs.

## What it is not
It is not an aggregator with automatic summaries.
It is not an RSS server.

## Alternatives
None cited as a replacement; FreshRSS and Miniflux are services it connects to.

## For you
Useful to organize your AI monitoring without an algorithm, with OPML export to avoid lock-in.
