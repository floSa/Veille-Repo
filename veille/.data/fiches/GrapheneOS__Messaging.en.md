# GrapheneOS/Messaging

> **SMS and MMS application** from GrapheneOS, for users of this system.

## The problem
The system needs a maintained SMS messaging app.

## What it actually does
Derived from AOSP Messaging, being rewritten in Kotlin and Jetpack Compose.
PR checks require lint, tests and minimum coverage.

## How it is wired
```mermaid
flowchart TD
  A["settings.gradle.kts"] --> B["app/"]
  C["libs.versions.toml"] --> B
  B --> D["src/com/"]
  D --> E["res/layout"]
  D --> F["jni/GifTranscoder.cpp"]
  G["AndroidManifest.xml"] --> D
```

## Trying it
```bash
./gradlew ktlintCheck :app:detektDebug
./gradlew :app:testDebugUnitTest
./gradlew :app:connectedDebugAndroidTest
```

## Cost and gotchas
Java and the Android SDK required; connected tests need a device. No license declared in the catalogue.

## What it is not
It is not an end-to-end encrypted messaging app.

## Alternatives
None named in the README.

## For you
Skip, as it is a system mobile application unrelated to data.
