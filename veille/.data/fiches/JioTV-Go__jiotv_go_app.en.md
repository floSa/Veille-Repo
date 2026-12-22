# JioTV-Go/jiotv_go_app

> **Native Android application** to watch JioTV, with M3U playlist export.

## The problem
Watching JioTV on various Android devices or in an external IPTV player.

## What it actually does
Single APK for Android 5 and later, with a setup wizard and built-in player.
Simple mode configures itself.
Expert mode lets you set server and ports and generate M3U playlists for VLC or TiviMate.

## How it is wired
```mermaid
flowchart TD
  A["settings.gradle"] --> B["app/build.gradle"]
  C["gradle/libs.versions.toml"] --> B
  D["app/version.gradle"] --> B
  B --> E["app/src"]
  F["proguard-rules.pro"] --> B
  B --> G["app/release"]
```

## Trying it
No documented command: install the APK from the releases.

## Cost and gotchas
You need a JioTV account, an Indian service. Access outside the official application may breach its terms (not documented).

## What it is not
It is neither a channel provider nor the official application.

## Alternatives
None named in the README.

## For you
Skip, as it is a TV player for the Indian market, unrelated to data.
