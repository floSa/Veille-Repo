# openAnimeFlow/AnimeFlow

> **Flutter client** for tracking and watching anime, with danmaku and super-resolution.

## The problem
Finding, tracking and watching series goes through several sites.

## What it actually does
Plays from sources configurable with XPath, displays scrolling comments, applies Anime4K in real time.
Syncs the Bangumi collection and identifies a series from a screenshot via trace.moe.

## How it is wired
```mermaid
flowchart TD
  main["lib/main.dart"] --> app["lib/app"]
  app --> feat["lib/features"]
  feat --> core["lib/core"]
  feat --> vp["packages/video_player"]
  arch["tool/architecture_guard"] --> feat
```

## Trying it
```bash
git clone https://github.com/openAnimeFlow/AnimeFlow.git
cd AnimeFlow
flutter pub get
flutter run -d linux --dart-define-from-file=dart_defines.json
```

## Cost and gotchas
Free; building requires Flutter and an identifier plus a secret for the AnimeFlow API. Super-resolution taxes the GPU.

## What it is not
Not a guaranteed licensed content source.
The file is AGPL-3.0 but the README speaks of a private licence for study: a contradiction.

## Alternatives
- None cited in the README.

## For you
Skip: leisure, with a contradictory licence; the architecture guard is the only detail worth noting.
