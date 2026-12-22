# aayush2622/Dartotsu

> Flutter application to track anime, manga and novel lists on five platforms.

## The problem
Lists are spread across several tracking services and several devices.

## What it actually does
Tracks with AniList, MyAnimeList, Simkl, Kitsu, MangaBaka and MangaUpdates.
Discovery, release calendar, social features and offline mode.
Third-party extensions can be added.

## How it is wired
```mermaid
flowchart TD
  MA["lib/main.dart"] --> DI["lib/DI.dart"]
  MA --> SCR["lib/Screen"]
  SCR --> CR["lib/Core"]
  SCR --> WG["lib/Widgets"]
  CR --> API["lib/Api"]
  NX["nix"] --> MA
```

## Trying it
```bash
nix run github:aayush2622/Dartotsu/main#prerelease
```

## Cost and gotchas
Free, with an account on the tracking services; responsibility for extension content is yours.

## What it is not
It is not a streaming service: no content is hosted or provided.

## Alternatives
- Dantotsu: the original application of which this is the rewrite.

## For you
Skip it: a leisure application with no data or AI value.
