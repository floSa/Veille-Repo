# jarnedemeulemeester/findroid

> **Native Android client for Jellyfin**, to watch movies and series from your server.

## The problem
The author wants a native interface to browse and play their Jellyfin media library on mobile.

## What it actually does
Browses and plays movies and series in direct play, without transcoding.
Allows downloading for offline playback.
Uses ExoPlayer or mpv, with picture-in-picture and segment skipping.

## How it is wired
```mermaid
flowchart TD
  PH["app/phone"] --> FILM["modes/film"]
  TV["app/tv"] --> FILM
  FILM --> CORE["core/src"]
  FILM --> PL["player/core"]
  PL --> PLL["player/local"]
  CORE --> DATA["data/src"]
```

## Trying it
No command documented.

## Cost and gotchas
Requires a Jellyfin server 12.0 or later. Early-stage project, bugs are expected; 313 open issues.

## What it is not
Not a media server, no transcoding.
Android TV is announced as a planned feature.

## Alternatives
No alternative named in the README.

## For you
Skip: leisure application for a personal media library.
