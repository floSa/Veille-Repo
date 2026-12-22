# rokwire/illinois-app

> **Official mobile application** of the University of Illinois, built on the Rokwire platform with Flutter.

## The problem
A campus wants to bring its services together in a single iOS and Android application.
Without a common base, each service is developed and published separately.

## What it actually does
Three entry points (dev, prod, test) converge on `mainImpl.dart`, which mounts the screens in `lib/ui`.
These screens rely on the Dart services and models.
The configuration is encrypted with AES128 and decrypted from the assets.

## How it is wired
```mermaid
flowchart TD
  MD["lib/mainDev.dart"] --> MI["lib/mainImpl.dart"]
  MP["lib/mainProd.dart"] --> MI
  MI --> UI["lib/ui"]
  UI --> SVC["lib/service"]
  SVC --> MOD["lib/model"]
  SCR["scripts/build.sh"] --> AND["android/app"]
```

## Trying it
```bash
git clone --recurse-submodules https://github.com/rokwire/illinois-app.git
sh ./scripts/prebuild_illinois.sh
flutter build apk --no-tree-shake-icons --flavor IllinoisDev -t lib/mainDev.dart
```

## Cost and gotchas
Flutter 3.44.4, Android Studio and Xcode required, plus private files (keys, Firebase, Google Maps) that the repository does not provide.
The `plugin` and `libs` repositories have to be cloned if missing.

## What it is not
Not a campus app template ready to rebrand: the Rokwire services and secrets are specific to the university.
The listed documentation dates from version 3.2.

## Alternatives
Not documented.

## For you
Skip for a data or MLOps profile: a campus business application, with no building block reusable for AI.
