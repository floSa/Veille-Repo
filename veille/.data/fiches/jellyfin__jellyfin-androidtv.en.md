# jellyfin/jellyfin-androidtv

> **Jellyfin client** for Android TV, Nvidia Shield and Fire TV.

## The problem
Watching your self-hosted media library on a television requires a remote-control interface.

## What it actually does
Connects to a Jellyfin server, browses and searches the library, plays through Media3/ExoPlayer with a media session and manages preferences.

## How it is wired
```mermaid
flowchart TD
  A["JellyfinApplication.kt"] --> DI["di Koin"]
  DI --> AU["auth"]
  DI --> PB["playback core"]
  PB --> EX["media3 exoplayer"]
  PB --> J["playback jellyfin"]
  J --> S["serveur Jellyfin"]
  AU --> S
```

## Trying it
```bash
./gradlew assembleDebug
```

## Cost and gotchas
A Jellyfin server is required. The `master` branch is unstable: start from a `release-x.y.z` branch.

## What it is not
Not the media server, and not a phone client.

## Alternatives
No alternative named in the README.

## For you
Skip: living room use, unrelated to data or AI.
