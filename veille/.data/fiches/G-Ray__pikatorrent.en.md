# G-Ray/pikatorrent

> Cross-platform torrent **client** with streaming playback, for the general public.

## The problem
Torrent clients are often designed for experienced users and poorly suited to mobile.

## What it actually does
Flutter application for Windows, Linux, macOS, Android and iOS (the latter experimental).
Downloads and streams media.
The `www` folder holds the website, `docs` the development and streaming documentation.

## How it is wired
```mermaid
flowchart TD
  LIB["app/lib main.dart"] --> AND["app/android"]
  LIB --> IOS["app/ios"]
  LIB --> MAC["app/macos"]
  LIB --> WIN["app/windows"]
  DST["docs/streaming.md"] --> LIB
  WC["www/content"] --> WL["www/lib"]
```

## Trying it
No command in the README: install from app stores or the published archives.

## Cost and gotchas
Free. The Linux zip requires `mpv`. Version 0.10.0 does not carry over old torrents without manual copying.

## What it is not
Not an anonymiser or a content provider.
Releases are announced as beta: features may change or break.

## Alternatives
- WebTorrent desktop: cited as the reference for streaming on desktop.

## For you
Skip: useful for personal use only, nothing for data or MLOps work.
