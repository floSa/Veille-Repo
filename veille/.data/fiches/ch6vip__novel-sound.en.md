# ch6vip/novel-sound

> **Android** and Windows **application** to read, listen to and watch Chinese novels, comics and series.

## The problem
Novels, audiobooks, mini-series and manga are scattered across several applications.

## What it actually does
Online reading or TXT and EPUB import, text-to-speech and audiobooks.
Mini-series and manga with progress resume, offline download, bookshelf and WebDAV backup.
C code handles decryption and audio speed.

## How it is wired
```mermaid
flowchart TD
  M["lib/main.dart"] --> P["lib/pages"]
  P --> W["lib/widgets"]
  P --> S["lib/services"]
  S --> MD["lib/models"]
  S --> C["native/crypto_core"]
  S --> T["native/audio_tempo"]
  PB["prebuilt/core"] --> S
```

## Trying it
No command documented in the README: APK or Windows archive to download.

## Cost and gotchas
Free, but online content depends on third parties and a device registration with them is required. Ad filters can block it. Precompiled libraries are bundled.

## What it is not
Not a host of works; rights remain with the authors. The backup includes neither local books nor the cache. No official Linux, iOS or Mac version.

## Alternatives
No alternative repository named in the README.

## For you
Skip: Chinese-language leisure depending on a third-party source of uncertain status, with no professional use.
