# ZhuJHua/moodiary

> **Private diary** in Flutter, usable offline, with encrypted sync and an optional assistant.

## The problem
Online diaries entrust very personal writing to a third party.

## What it actually does
Rich text with images, audio and video, full-text search, categories and biometric lock.
Exports to Markdown, Word or PDF; syncs through WebDAV or S3, with optional end-to-end encryption.
An assistant plugs into an OpenAI or Anthropic compatible provider.

## How it is wired
```mermaid
flowchart TD
  ML["mobile/lib/main.dart"] --> PF["packages/feature"]
  PF --> PB["packages/feature_base"]
  PB --> PC["packages/core"]
  PC --> PN["packages/foundation"]
  PN --> SQ["third_party/sqlite3"]
  TC["tool/check_layers.dart"] --> PF
```

## Trying it
No documented command. Download an installer from the Releases.

## Cost and gotchas
Free. The assistant uses your API key and then sends the diary content to the chosen provider.

## What it is not
Not a hosted service: backup and sync have to be configured yourself.

## Alternatives
None named in the README.

## For you
Skip it for work: a personal application; its layering checked by script remains an idea worth noting.
