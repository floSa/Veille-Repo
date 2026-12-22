# Spotui/Spotui

> **Android clone** of Spotify linked to the user's account, in Jetpack Compose.

## The problem
The author wants the Spotify experience in a third-party application. The README states no other need.

## What it actually does
Manages playlists, liked tracks, synced lyrics and the account's recommendation queue. The audio stream comes from YouTube, with downloads, including FLAC resolved through a third-party project.

## How it is wired
```mermaid
flowchart TD
  SET["settings.gradle.kts"] --> APP["app - interface Compose"]
  APP --> SPO["spotify - métadonnées"]
  APP --> INN["innertube - flux YouTube"]
  SPO --> INN
  SIGN["sign-release.sh"] --> APP
```

## Trying it
No command documented.

## Cost and gotchas
Spotify account needed. Listening and downloading outside the official channels risks breaching Spotify's terms and copyright, with possible account suspension.

## What it is not
It is not an official application; it says it is for educational purposes. Any change in the underlying services can break it.

## Alternatives
- Meld: the metadata and stream layer whose work it builds on.
- Neptune: the original clone.

## For you
Skip: legal and account risk, with no value for a data profile.
