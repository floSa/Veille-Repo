# xigua222/photoo

> **Android app for sorting photos** by swiping cards, with fully local analysis.

## The problem
Sorting thousands of photos one by one is discouraging.

## What it actually does
You swipe to delete, favorite or keep, in batches of 16.
It spots similar or failed photos, compresses, retouches colors and produces statistics.
Embedded models run on the phone, without sending the photos anywhere.

## How it is wired
```mermaid
flowchart TD
  GR["android/gradle"] --> APP["android/app"]
  SC["android/scripts"] --> TF["model.tflite"]
  SC --> COL["palettes JSON"]
  TF --> APP
  COL --> APP
```

## Trying it
```bash
cd android
./gradlew assembleDebug
```

## Cost and gotchas
Free, but the license forbids modification, redistribution and commercial use.
The repository contains redacted snapshots of the code, and building requires the Android SDK.

## What it is not
It is not free software.
The local-only promise comes from the author and the published code only follows certain versions.

## Alternatives
None named in the README.

## For you
Skip, because the license forbids reuse and the use is personal.
