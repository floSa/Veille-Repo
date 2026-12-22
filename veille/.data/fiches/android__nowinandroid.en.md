# android/nowinandroid

> **Reference Android app** in Kotlin and Compose, for learning the recommended architecture.

## The problem
A real, modular example showing Android best practices together is often missing.

## What it actually does
It displays Android news, lets you follow topics, bookmark and search.
Offline-first data (Room, DataStore), sync via WorkManager, Hilt injection.
Tests with test doubles instead of mocks, screenshot tests and startup profiles.

## How it is wired
```mermaid
flowchart TD
  M["MainActivity.kt"] --> N["Navigator.kt"]
  N --> F["modules feature"]
  F --> D["core/domain"]
  D --> R["repositories offline-first"]
  R --> DB["NiaDatabase.kt"]
  R --> Net["NiaNetworkDataSource.kt"]
  Sy["SyncWorker.kt"] --> R
```

## Trying it
```bash
./gradlew assembleRelease -PenableComposeCompilerMetrics=true -PenableComposeCompilerReports=true
```
To run the app, import into Android Studio and use the `demoDebug` variant.

## Cost and gotchas
Stable Android Studio required. The backend of the `prod` variant is not public.

## What it is not
Not a template to publish as is: work in progress.
Do not run `./gradlew test` across all variants.

## Alternatives
not documented

## For you
Skip: an Android reference, unrelated to data or AI.
