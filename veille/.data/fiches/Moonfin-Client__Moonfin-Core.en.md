# Moonfin-Client/Moonfin-Core

> Flutter **media client** for Jellyfin, Emby, Plex and Silo servers on all screens.

## The problem
Official clients differ from one device to another and offer little customization.

## What it actually does
A common codebase covers mobile, desktop, TV and web: HDR and Dolby Vision playback, offline downloads, books and retro games.
It merges several servers into one library.
Some features (phrase search, calendar, notifications) go through the Moonbase server plugin.

## How it is wired
```mermaid
flowchart TD
  main["lib/main.dart"] --> ui["lib/ui/"]
  ui --> data["lib/data/"]
  ui --> play["lib/playback/"]
  data --> core["server_core/"]
  emby["server_emby/"] --> core
  silo["server_silo/"] --> core
  play --> vid["moonfin_native_video/"]
```

## Trying it
```bash
git clone https://github.com/Moonfin-Client/Moonfin-Core.git
cd Moonfin-Core
flutter pub get
```

## Cost and gotchas
You need an existing media server. Building requires Flutter 3.47 and the toolchain of each target.
With Silo, several features are hidden or missing.

## What it is not
It is not a media server and provides no content.

## Alternatives
No alternative named in the README.

## For you
Skip it: a home hobby, unrelated to data or AI.
