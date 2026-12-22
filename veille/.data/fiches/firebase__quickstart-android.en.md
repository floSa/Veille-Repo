# firebase/quickstart-android

> **Android samples, one per Firebase API, for developers discovering the platform.**

## The problem
Plugging a Firebase service into an Android app requires knowing each SDK's configuration and calls.
Without a runnable example, you grope through the documentation.

## What it actually does
A collection of independent Android Studio projects: Auth, Firestore, Realtime Database, Storage, Cloud Messaging, Cloud Functions, Firebase AI Logic, Crashlytics, Remote Config, etc.
Each sample runs on a device or emulator, once added to a Firebase project.
A `mock-google-services.json` lets you build without a real project.

## How it is wired
```mermaid
flowchart TD
  SET["settings.gradle.kts"] --> AUTH["auth/app"]
  SET --> FS["firestore/app"]
  SET --> MSG["messaging/app"]
  SET --> AI["firebase-ai/app"]
  MOCK["mock-google-services.json"] --> AUTH
  LINT["internal/lint"] --> AUTH
```

## Trying it
No command documented in the README: open a sample in Android Studio, copy `google-services.json` into its `app/` folder, then run.

## Cost and gotchas
A Firebase account and a `google-services.json` file are required, with the sample's exact `applicationId` as the package name.
Some services may be billed beyond the free tier; prices not documented in the README.

## What it is not
Not a library nor a complete application template: these are isolated demonstrations.
No portability outside Firebase.

## Alternatives
None cited in the README.

## For you
Ignore it for a data / AI / MLOps profile: useful only if you have to integrate Firebase AI Logic into an Android app.
