# solkin/appteka-android

> **Alternative Android app store** for discovering, downloading and publishing APKs.

## The problem
Distributing or finding an APK outside the official stores means relying on files passed around with no catalogue or reviews.

## What it actually does
Browse and download applications, publish them, extract the APK of an installed application.
Profiles, ratings, reviews, favourites and real-time chat.
Kotlin in MVP with Dagger 2, RxJava 3, Retrofit and OkHttp.

## How it is wired
```mermaid
flowchart TD
  BG["app/build.gradle"] --> SRC["app/src Kotlin MVP"]
  PG["app/proguard-project.txt"] --> BG
  SRC --> KROP["krop/src recadrage"]
  QA["qa/bdui tests"] --> SRC
  FL["fastlane/metadata"] --> BG
```

## Trying it
```bash
git clone https://github.com/solkin/appteka-android.git
cd appteka-android
./gradlew assembleDebug
```

## Cost and gotchas
Free. Building requires Android Studio, JDK 17 and SDK API 37.
APKs are published by users: an antivirus scans them, the team disclaims all liability.

## What it is not
It is not an official store or a hand-checked catalogue.
The published code is the client; the README does not describe the server.

## Alternatives
None cited in the README.

## For you
Skip for a data or AI profile, since it is a consumer mobile app store with no data side.
