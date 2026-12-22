# damontecres/Wholphin

> **Android TV client for Jellyfin, with a Plex-inspired interface.**

## The problem
Users coming from Plex cannot find their bearings in the official Jellyfin client.

## What it actually does
Interface rewritten from scratch, customisable home screen and drawer navigation.
Playback through ExoPlayer or MPV, with subtitle settings, live TV and music.
Seerr integration to discover films, depending on the installation source.

## How it is wired
```mermaid
flowchart TD
  ACT["MainActivity.kt"] --> MAIN["MainContent.kt"]
  MAIN --> HOME["HomePage.kt"]
  HOME --> DET["MovieDetails.kt"]
  DET --> PLAY["PlayerFactory.kt"]
  HOME --> DATA["HomeDataService.kt"]
  DATA --> JF["Serveur Jellyfin"]
```

## Trying it
No documented command. Install through Google Play, Amazon Appstore or the APKs from the releases.

## Cost and gotchas
Requires Android 6 or Fire TV OS 6 and a Jellyfin 10.10 or 10.11 server.
Some features require server-side plugins.

## What it is not
Not a fork of the official client nor a media server: without Jellyfin, the app is useless.

## Alternatives
- Official Jellyfin client: the standard route if the Plex interface does not appeal to you.

## For you
Skip it for work, as it is a living-room comfort for people who already host Jellyfin.
