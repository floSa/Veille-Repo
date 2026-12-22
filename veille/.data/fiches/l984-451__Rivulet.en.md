# l984-451/Rivulet

> **Native Apple TV and iOS player for Plex, Jellyfin, Emby and live TV.**

## The problem
Existing players handle live TV and HomePod output on tvOS poorly.

## What it actually does
Plays many containers and codecs with HDR and subtitles.
Handles IPTV sources, a guide and four simultaneous channels.
Offers music with lyrics and trivia during playback.
The shared code serves three Apple targets.

## How it is wired
```mermaid
flowchart TD
  PX["RivuletCore/Plex"] --> MP["MediaProvider"]
  MP --> TV["Rivulet tvOS"]
  PB["Playback Aether"] --> TV
  LT["LiveTV"] --> TV
  MP --> IOS["RivuletiOS"]
  MP --> MAC["RivuletMac"]
```

## Trying it
```bash
cp RivuletCore/Config/Secrets.swift.template RivuletCore/Config/Secrets.swift
open Rivulet.xcodeproj
```

## Cost and gotchas
Xcode 27 and a media source to supply.
PolyForm Noncommercial: selling it or integrating it into a paid product is forbidden.

## What it is not
Not a media server or a channel provider.
Not free software in the usual sense; 116 open issues.

## Alternatives
No alternative named in the README; AetherEngine is only the playback engine.

## For you
Skip it: an Apple media player, unrelated to your data or AI topics.
