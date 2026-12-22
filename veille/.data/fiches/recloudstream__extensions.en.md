# recloudstream/extensions

> **Collection of extensions** for the Cloudstream Android video player app.

## The problem
The app needs providers to access video sources.

## What it actually does
Gathers Gradle modules in Kotlin, each with a plugin and a provider.
Covers in particular Twitch, YouTube, Dailymotion, Internet Archive and Invidious.
Publishes a `repo.json` that serves as an installation catalog.

## How it is wired
```mermaid
flowchart TD
  SG["settings.gradle.kts"] --> BG["build.gradle.kts"]
  BG --> TP["TwitchPlugin.kt"]
  TP --> TV["TwitchProvider.kt"]
  BG --> YP["YoutubePlugin.kt"]
  RJ["repo.json"] --> BG
```

## Trying it
No command documented.

## Cost and gotchas
Requires the Cloudstream app. The terms of use of the source sites apply.
No license declared.

## What it is not
Not a standalone app.
Not a content host.

## Alternatives
- Aliucord: cited as the basis of the plugin system, for an entirely different use (Discord mobile).

## For you
Skip: video player extensions, no use in data or MLOps.
