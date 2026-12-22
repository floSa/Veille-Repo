# Sam42a/DUNE

> **Fork** of the Jellyfin Android TV client with a reworked interface, for televisions.

## The problem
Some users want a home screen and customisation different from the official client.

## What it actually does
Redesigned home, themes including OLED, customisable rows, subtitle settings.
Voice search and built-in updates.
Playback goes through media3 and the Jellyfin server.

## How it is wired
```mermaid
flowchart TD
  UI["app/src"] --> CORE["playback/core"]
  CORE --> M3["playback/media3"]
  CORE --> JF["playback/jellyfin"]
  UI --> PREF["preference"]
  GR["app/build.gradle.kts"] --> CAT["libs.versions.toml"]
```

## Trying it
```bash
git clone https://github.com/Sam42a/DUNE.git
cd DUNE-main
./gradlew assembleStandardRelease
```

## Cost and gotchas
Free, Jellyfin server required, OpenJDK 21 and SDK 35 to compile. Archived repo: no more fixes.

## What it is not
Not an official Jellyfin product.
Not a media server.

## Alternatives
- jellyfin/jellyfin-androidtv: the official, maintained client.

## For you
Skip: archived repo and unrelated to data; the official client is preferable.
