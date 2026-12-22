# oxyroid/M3UAndroid

> **An ad-free IPTV player for Android phones, tablets and TVs.**

## The problem
Playing your own IPTV playlists on Android and TV without an ad-cluttered application.

## What it actually does
Plays streams from playlists supplied by the user.
Offers an extension system to add sources.
Comes as a phone app and a TV app, organised into Gradle modules.

## How it is wired
```mermaid
flowchart TD
  A1["app/smartphone"] --> B1["business/playlist"]
  A2["app/tv"] --> B1
  B1 --> D1["data/src"]
  D1 --> E2["extension/runtime"]
  E2 --> E1["extension/api"]
  E3["extension/sdk-android"] --> E1
```

## Trying it
No documented command. APK via GitHub releases or nightly versions.

## Cost and gotchas
Free, but no content supplied: you need your own playlists. Archived repository, GPL-3.0.

## What it is not
It is not a television channel service.
It is no longer maintained in the repository's current state.

## Alternatives
None named in the README.

## For you
Skip: an archived leisure application, with nothing to reuse for data or AI.
