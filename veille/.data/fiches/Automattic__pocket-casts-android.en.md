# Automattic/pocket-casts-android

> **Code of the Pocket Casts podcast app for Android, for listeners and contributors.**

## The problem
Following and syncing podcasts requires a dedicated player.
This repository lets you read and modify its code.

## What it actually does
Mobile, watch, TV and car applications, split into Gradle modules.
Data repositories combine network calls and a local database.
A Tasker integration module is included.

## How it is wired
```mermaid
flowchart TD
  app["app/"] --> ply["features/player"]
  auto["automotive/"] --> ply
  ply --> repo["repositories"]
  repo --> srv["servers"]
  repo --> mod["model"]
  bk[".buildkite/"] --> fl["fastlane/"]
```

## Trying it
```bash
./gradlew :app:assembleDebugProd
./gradlew :app:installDebugProd
./gradlew :app:testDebugUnitTest
```

## Cost and gotchas
Android Studio to build; release builds require secrets that are not provided.
The app's pricing is not detailed in the README.

## What it is not
It is not a self-hosted podcast server.
The repository does not contain the online service.

## Alternatives
No alternative named in the README.

## For you
Skip it: a consumer application; at best an example of modular Android architecture, outside data / AI.
