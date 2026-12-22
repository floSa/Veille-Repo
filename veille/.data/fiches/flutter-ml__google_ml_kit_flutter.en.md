# flutter-ml/google_ml_kit_flutter

> **Flutter plugins exposing Google ML Kit on the device, for mobile developers.**

## The problem
ML Kit exists only natively on Android and iOS.
Without a bridge, a Flutter app has to write each platform's code itself.

## What it actually does
One plugin per function: barcodes, faces, text, pose, translation, digital ink, etc.
Calls go through platform channels, no computation happens in Dart.
Adds GenAI APIs (summarisation, rewriting) reserved for Android devices with AICore.
Shared types live in `google_mlkit_commons`.

## How it is wired
```mermaid
flowchart TD
  EX["packages/example"] --> TEXT["google_mlkit_text_recognition"]
  EX --> INK["google_mlkit_digital_ink_recognition"]
  TEXT --> COM["google_mlkit_commons"]
  INK --> COM
  ENT["google_mlkit_entity_extraction"] --> COM
  PUB["scripts/publish.sh"] --> TEXT
```

## Trying it
No command documented. The plugins are added to `pubspec.yaml` from pub.dev; an example app is in `packages/example`.

## Cost and gotchas
Requires Flutter, Xcode 15.3+ with iOS 15 minimum, or Android SDK 21 to 26 depending on the plugin.
On iOS, publisher flags and model bundles to add by hand.

## What it is not
It is not a Google product, and neither web nor desktop is supported.
Several APIs are in beta or alpha, and some are Android only.

## Alternatives
None named in the README.

## For you
Ignore it outside a Flutter mobile app, since this bridge brings nothing to a data or server pipeline.
