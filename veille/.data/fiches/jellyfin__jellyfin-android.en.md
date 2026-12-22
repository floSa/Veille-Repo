# jellyfin/jellyfin-android

> **Official Android application for connecting to a Jellyfin media server.**

## The problem
Accessing your media server from a mobile browser remains impractical.
It lacks native Android integration.

## What it actually does
The application wraps the official web client in a native Kotlin shell.
Two variants: proprietary with Chromecast, free software without.
It is distributed on Google Play, Amazon and F-Droid.

## How it is wired
```mermaid
flowchart TD
  set["settings.gradle.kts"] --> root["build.gradle.kts"]
  src["buildSrc/src"] --> root
  root --> mod["app/build.gradle.kts"]
  mod --> app["app/src"]
  schema["app/schemas"] --> app
  app --> meta["fastlane/metadata"]
```

## Trying it
```bash
git clone https://github.com/jellyfin/jellyfin-android.git
cd jellyfin-android
./gradlew assembleDebug
./gradlew installDebug
```

## Cost and gotchas
You need an existing Jellyfin server, and the Android SDK to compile.
235 open issues.

## What it is not
It is not the Jellyfin server.
It is not a fully native interface.

## Alternatives
No alternative named in the README.

## For you
Skip: useful only if you host Jellyfin at home, no value for a data / AI profile.
