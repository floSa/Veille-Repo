# LUC4N3X/Levyra-deepsound

> Music player for Android, Android TV, Windows and Linux, mixing streaming and local files.

## The problem
Streaming services lock in your library, playlists and history; local players ignore streaming and synced lyrics.

## What it actually does
A single library for streamed tracks and local files, offline downloads with embedded cover art and lyrics, word-by-word lyrics, 10-band equalizer with AutoEQ profiles, local "Vault" backup, playlist import from Spotify, Apple Music, Deezer, optional YouTube Music login. Kotlin and Compose Multiplatform code. No account, no ads, no telemetry according to the README.

## How it is wired
Simplified diagram based on the sheet, no diagram supplied.
```mermaid
flowchart TD
  A[Kotlin Compose Multiplatform] --> B[Media3 ExoPlayer Android]
  A --> C[libVLC Windows Linux]
  A --> D[LevyraExtractor]
  A --> E[Base locale et Vault]
  D --> F[Services tiers de streaming]
  A --> G[LRCLIB BetterLyrics]
```

## Trying it
No command is documented in the part of the README provided: download the release from the repository's Releases.

## Cost and gotchas
Free. It depends on third-party services that may change or block access at any time. The project does not control the stream and FLAC sources.

## What it is not
Not a music hosting service. The README repeats that downloading requires having the right to do so; the experimental network tools do not guarantee getting around blocks.

## Alternatives
No alternative cited in the README (it builds on NewPipeExtractor and Metrolist as references).

## For you
Ignore: consumer player unrelated to data / AI / MLOps, with an added legal risk depending on the stream sources used.
