# zacharee/Bifrost

> **Graphical downloader** for Samsung firmware, cross-platform, for tinkerers and phone repairers.

## The problem
Getting official Samsung firmware for a given region often goes through unreliable third-party sites or Windows-only tools.

## What it actually does
It downloads firmware from Samsung's servers, with a choice of region (CSC).
The logic comes from Samloader, ported from Python to Kotlin.
A single Compose interface runs on Windows, Linux, macOS, Android and iOS.

## How it is wired
```mermaid
flowchart TD
  BG["build.gradle.kts"] --> CB["common/build.gradle.kts"]
  CB --> CS["common/src"]
  CS --> AND["android/src"]
  CS --> DSK["desktop/src"]
  CS --> IOS["iosApp/iosApp"]
  DSK --> CONV["conveyor.conf"]
```

## Trying it
```bash
brew install --cask bifrost
```
Or the binaries from the Releases page. For development: `./gradlew :desktop:run`.

## Cost and gotchas
Free. Samsung sometimes throttles the speed and returns 400/401 errors. Error reports are sent to Bugsnag. Some antivirus software flags it because of a malicious namesake.

## What it is not
Not a flashing tool: it downloads. It does not provide full watch firmware, which Samsung does not publish.

## Alternatives
No alternative offered; Samloader is only cited as the code base.

## For you
Useful if you reinstall a Samsung, unrelated to data or AI: keep it out of your professional watch.
