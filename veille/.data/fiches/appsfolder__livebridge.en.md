# appsfolder/livebridge

> **Android app** that converts ordinary notifications into Live Updates on Android 16.

## The problem
Many apps do not take advantage of Android 16's Live Updates.
Tracking a ride or a delivery remains a plain notification.

## What it actually does
It reads notifications and turns progress bars into Live Updates.
It detects taxis, deliveries or weather, extracts one-time codes and displays island-style navigation.
Filtering and presentation are configured per app, with parsing dictionaries.

## How it is wired
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> SCR["lib/screens"]
  SCR --> WID["lib/widgets"]
  SCR --> MOD["lib/models"]
  MOD --> NAT["android/app Kotlin natif"]
  GR["android/build.gradle.kts"] --> NAT
  TST["test/"] --> MOD
```

## Trying it
```bash
flutter pub get
flutter run
flutter build apk --release
```

## Cost and gotchas
Free, APK to install with Play Protect disabled, Android 16 device required. It asks for access to all notifications, one-time codes included. Building requires Flutter 3.35.7.

## What it is not
Not compatible with every manufacturer: it does not work on Chinese OriginOS nor on CMF devices.
Development is active and behaviour varies by manufacturer.

## Alternatives
None cited in the README.

## For you
Skip, since it is a mobile convenience unrelated to data, and it requires sensitive permissions on notifications.
