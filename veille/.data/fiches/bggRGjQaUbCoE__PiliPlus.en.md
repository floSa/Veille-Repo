# bggRGjQaUbCoE/PiliPlus

> **Third-party Bilibili client** in Flutter for mobile and desktop, aimed at Chinese-speaking viewers.

## The problem
The author wants an experience different from the official client, with more settings.

## What it actually does
Videos, live streams, danmaku, subtitles, offline playback, DLNA, multiple accounts, SponsorBlock.
Calls Bilibili's REST and gRPC APIs, with a custom player.

## How it is wired
```mermaid
flowchart TD
  M["main.dart"] --> R["app_pages.dart"]
  R --> P["pages"]
  P --> H["http/init.dart"]
  P --> G["grpc_req.dart"]
  H --> B["services Bilibili"]
  G --> B
  P --> V["pl_player"]
  P --> A["account_mgr.dart"]
```

## Trying it
No documented command: download from Releases or build locally.

## Cost and gotchas
GPL-3.0. A Bilibili account for personal features. The author says: for learning and testing, delete within 24 hours.

## What it is not
Not an official application; high definition is not unlocked.
Depends on APIs with no guarantees.

## Alternatives
- guozhigq/pilipala: the original project.
- orz12/PiliPalaX: the upstream project.

## For you
Skip: a hobby client on an unofficial API, of no data or AI interest.
