# abdallahmehiz/mpvKt

> **Android video player** based on mpv-android, with a reworked interface.

## The problem
The mpv-android interface is considered rudimentary.

## What it actually does
Redesigned player interface, history, sleep timer, speed presets and picture-in-picture.

## How it is wired
```mermaid
flowchart TD
  ROOT["build.gradle.kts"] --> ABG["app/build.gradle.kts"]
  V["libs.versions.toml"] --> ABG
  ABG --> SRC["app/src"]
  DET["detekt.yml"] --> SRC
  SRC --> FL["fastlane/metadata"]
```

## Trying it
No documented command: download the application from the GitHub releases.

## Cost and gotchas
Free. Very short README.

## What it is not
It is not a streaming service.

## Alternatives
mpv-android: the original base, with its standard interface.

## For you
Skip it, as it is a mobile player unrelated to your job.
