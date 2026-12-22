# rumboalla/apkupdater

> Android application that looks for updates to installed apps across several sources.

## The problem
Apps installed outside the Play Store do not update on their own.

## What it actually does
Queries APKMirror, Aptoide, F-Droid, IzzyOnDroid, APKPure, GitLab, GitHub and Google Play.
Scheduled checks with notification, direct or root installation.
No ads or tracking according to the README.

## How it is wired
```mermaid
flowchart TD
  sk["settings.gradle.kts"] --> ab["app/build.gradle.kts"]
  bk["build.gradle.kts"] --> ab
  ab --> as["app/src"]
  ab --> pr["proguard-rules.pro"]
  as --> fl["fastlane/metadata"]
```

## Trying it
No command documented: install the stable release.

## Cost and gotchas
Free, GPL-3.0. Android 5 to 14; trust in each APK depends on the source.

## What it is not
Not an app store.
Does not guarantee the authenticity of APKs from third-party aggregators.

## Alternatives
No alternative repository named in the README.

## For you
Skip it: personal mobile comfort, unrelated to data.
