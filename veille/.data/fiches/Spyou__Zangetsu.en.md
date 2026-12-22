# Spyou/Zangetsu

> Android, TV and iOS application for tracking and viewing anime, films, manga and novels.

## The problem
Lists, history and progress are scattered across several applications and devices.

## What it actually does
Three modes (video, manga, novel), each with its own sources and reader, and a TV interface for a remote control.
Syncs progress and lists with services such as AniList and Simkl.
Sources go through third-party extensions; the application updates itself from GitHub.

## How it is wired
```mermaid
flowchart TD
  USER["Utilisateur"] --> CAT["Découverte"]
  CAT --> EXT["AniyomiSourceManager.kt"]
  CAT --> MAN["MihonSourceManager.kt"]
  USER --> PLAY["ExoPlayerView.kt"]
  USER --> SYNC["SyncAPI.kt"]
  SYNC --> ANI["AniListApi.kt"]
  SYNC --> SIM["SimklApi.kt"]
```

## Trying it
No command documented: download the matching APK from GitHub Releases.

## Cost and gotchas
Free. The legality of the content depends on the extensions chosen, for which you are responsible.

## What it is not
It is not a streaming service: it neither hosts nor provides content or extensions.

## Alternatives
No alternative named in the README.

## For you
Skip: a hobby application, with a legal risk tied to third-party extensions.
