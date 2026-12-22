# android/platform-samples

> **Isolated samples** of Android platform APIs, sorted by theme, for mobile developers.

## The problem
An Android API's documentation does not always show minimal code that runs.

## What it actually does
Samples for accessibility, camera, connectivity, graphics, location, privacy, storage and UI, gathered by an `app` module that lists them.
Each folder has its own README.

## How it is wired
```mermaid
flowchart TD
  L["libs.versions.toml"] --> APP["app : liste des exemples"]
  APP --> UI["samples/user-interface"]
  APP --> CON["samples/connectivity"]
  APP --> CAM["samples/camera"]
  SHA["shared"] --> CAM
```

## Trying it
The README asks you to clone, open the project in Android Studio and run the `app` configuration.
```bash
./gradlew --init-script gradle/spotless-init.gradle.kts spotlessApply
```

## Cost and gotchas
Free, but Android Studio is necessary.
The code is deliberately simplified.

## What it is not
It is not production code: the README points to Now In Android for best practices.

## Alternatives
- Now In Android: cited in the README to see best practices in a complete app.

## For you
Skip unless you have to integrate a model into an Android app, since these are API samples and not inference ones.
