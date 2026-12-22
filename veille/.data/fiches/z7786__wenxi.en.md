# z7786/wenxi

> **Cross-platform manager** for Chinese cloud drives, with search and download.

## The problem
Each Chinese storage service requires its own app to browse, share and download.

## What it actually does
Flutter application with a Go engine (Gopeed) handling 17 drives: share link parsing, public search, HTTP and BitTorrent transfers, video player, DLNA and local network exchange.

## How it is wired
```mermaid
flowchart TD
  A["main.dart"] --> B["lib/ui"]
  B --> C["lib/data"]
  C --> D["lib/domain"]
  B --> E["lib/playback"]
  C --> F["native/gopeed"]
  C --> G["lib/platform"]
  E --> H["media_kit"]
```

## Trying it
No command documented: packages are in the releases, with `SHA256SUMS.txt`.

## Cost and gotchas
Accounts required per service; backups are in clear text and contain the credentials. The online viewer sends files and links to a third party. iOS and macOS are unsigned test versions.

## What it is not
Not an official client of these services; the interfaces may break. A public share may point to illegal content.

## Alternatives
None cited in the README.

## For you
Skip it: handing the credentials of many services to a recent application is a risk, with no data use.
