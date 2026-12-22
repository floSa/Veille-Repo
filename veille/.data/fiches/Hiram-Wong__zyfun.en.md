# Hiram-Wong/zyfun

> **A desktop media player aggregating videos and live channels from imported sources.**

## The problem
Watching videos, IPTV and network drive content means juggling players and source lists.
Nothing centralizes them.

## What it actually does
An Electron application for Windows, macOS and Linux with several playback engines.
Imports sources as JSON: video sites, IPTV lists, URL parsers, drives.
WebDAV or iCloud backup, and a key to hide the window.

## How it is wired
```mermaid
flowchart TD
  REN["src/renderer"] --> PRE["src/preload"]
  PRE --> MAIN["src/main"]
  MAIN --> VLC["packages/vlc"]
  MAIN --> CR["packages/crypto"]
  MAIN --> RES["resources"]
  EB["electron-builder.yml"] --> MAIN
```

## Trying it
```bash
./zyfun.AppImage --no-sandbox
```

## Cost and gotchas
No source is provided; the legality of imported streams is your responsibility.
The suggested macOS troubleshooting disables Gatekeeper (`spctl --master-disable`), which should be avoided.

## What it is not
Not a streaming service nor a content catalog.
The author reserves it for study, with no commercial use, and asks you to uninstall it within 24 hours.

## Alternatives
None cited in the README; ZY-Player is mentioned as a predecessor.

## For you
Skip it: a leisure app unrelated to data, with sources of uncertain provenance.
