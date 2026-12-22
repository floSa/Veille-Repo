# Nandanrmenon/florid

> **Modern Android client for browsing and installing F-Droid's free applications.**

## The problem
The official F-Droid client has an interface some users consider dated.
Finding and updating free applications should stay simple.

## What it actually does
Flutter application in Material 3 with search, categories, download, installation and update detection.
It syncs the repository and caches it locally.

## How it is wired
```mermaid
flowchart TD
  API["fdroid_api_service.dart"] --> DBS["database_service.dart"]
  AP["app_provider.dart"] --> API
  HOME["home_screen.dart"] --> AP
  DET["app_details_screen.dart"] --> DP["download_provider.dart"]
  DP --> ANDR["MainActivity.kt"]
  UPD["update_check_service.dart"] --> AP
```

## Trying it
```bash
flutter pub get
flutter run
flutter build apk --split-per-abi
```

## Cost and gotchas
Free; Flutter, Dart 3.9.2 and the Android SDK to build.
The README mentions an analytics page, to be examined before use.

## What it is not
Not a product affiliated with F-Droid.
Not an application repository, only a client.

## Alternatives
None named in the README.

## For you
Skip it: personal Android comfort, unrelated to your topics.
