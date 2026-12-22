# wikimedia/apps-android-wikipedia

> **Source code** of the official Wikipedia app for Android, intended for contributors.

## The problem
Browsing Wikipedia comfortably on mobile calls for a dedicated app.

## What it actually does
Most of the code is in `app/src`, with the database schemas in `app/schemas`.
Gradle configures the build and `baselineprofile` optimizes startup.
fastlane and Python scripts publish the app and its metadata.
The documentation is on the wiki, the tickets on Phabricator.

## How it is wired
```mermaid
flowchart TD
  root["build.gradle.kts"] --> appg["app/build.gradle"]
  appg --> src["app/src"]
  src --> schemas["app/schemas"]
  base["baselineprofile"] --> src
  py["upload-all.py"] --> fast["fastlane/metadata"]
```

## Trying it
```bash
# Aucune commande documentée dans le README.
```

## Cost and gotchas
Free, Apache-2.0. You need the Android toolchain to compile.
The README does not describe installation: see the wiki.

## What it is not
Not a library or an API for accessing Wikipedia content.
Not a training data repository.

## Alternatives
No alternative named in the README.

## For you
Skip: an example of a well-established Android app, but nothing to take from it for data or AI.
