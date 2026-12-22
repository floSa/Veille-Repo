# android/camera-samples

> **Catalogue of samples** for Camera2 and CameraX in Compose, for Android developers.

## The problem
Android's camera APIs are verbose, and every feature needs plumbing before the first try.

## What it actually does
A single application lists samples by category: photo, video, ML Kit, extensions, manual controls.
Each sample is a standalone Gradle module reusing `core-camera`, `core-ui` and `core-theme`.
The `createSample` task generates the skeleton of a new sample.

## How it is wired
```mermaid
flowchart TD
  app["app SampleCatalog.kt"] --> s1["camera2-takeaphoto"]
  app --> s2["camerax-ultrahdr"]
  s1 --> ui["core-ui CameraSampleScaffold"]
  s2 --> ui
  ui --> cam["core-camera"]
  ui --> theme["core-theme"]
```

## Trying it
The README asks you to clone the repository then run the `app` configuration in Android Studio.
```bash
./gradlew createSample -PsampleName="camera2-flash" -PscreenName="Camera2FlashScreen" -Ptitle="Camera2 • Flash" -Pdesc="Toggle the flash with Camera2" -Ptype="camera2"
./gradlew spotlessApply
```

## Cost and gotchas
Recent Android Studio; a physical device for extensions, slow motion and ML. No Firebase required.

## What it is not
It is not a library to integrate, but demonstration code.
The catalogue declares no detected license: check the headers before copying.

## Alternatives
None named in the README.

## For you
Skip unless you have an on-device vision project on Android, where the `ImageAnalysis` samples with ML Kit would save time.
