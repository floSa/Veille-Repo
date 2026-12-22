# openfoodfacts/smooth-app

> **Open Food Facts' Flutter mobile app** that scans food products and compares them.

## The problem
Comparing products on the shelf by health, allergens or environment is slow and unreadable on packaging.

## What it actually does
It scans a barcode and shows in green, red or grey whether the product matches the chosen preferences.
The product page draws on the collaborative Open Food Facts database: Nutri-Score, Eco-Score, additives, allergens, salt.
You can complete an unknown product by photographing it. API exchanges go through the openfoodfacts-dart package.

## How it is wired
```mermaid
flowchart TD
  smooth["packages/smooth_app"] --> scanner["packages/scanner"]
  smooth --> store["packages/app_store"]
  ci["ci/pub_get.sh"] --> smooth
  crowdin["crowdin.yml"] --> smooth
  fvm[".fvmrc"] --> smooth
  release["release-please-config.json"] --> lane["fastlane/metadata"]
```

## Trying it
```bash
fvm install 3.47.9
fvm use 3.47.9
flutter pub get .
flutter run -t lib/entrypoints/dev/main_dev.dart
```
The last two are run in `packages/smooth_app`.

## Cost and gotchas
Free to use (Play Store, F-Droid, App Store). Building requires Flutter 3.47.9.
A camera dependency conflict may require `flutter pub cache clean`.

## What it is not
It is not the database: that is a separate service.
Desktop (Linux, macOS, Windows) is only for development.

## Alternatives
No alternative named in the README.

## For you
The Flutter code is of little concern to you, but the project deserves a look since it feeds an open food database usable for data analysis.
