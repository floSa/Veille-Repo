# zacharee/InstallWithOptions

> **Android app that installs APKs with advanced options, via Shizuku, without ADB.**

## The problem
Installing a test app, downgrading a package or bypassing a too-low target SDK requires ADB and a computer.

## What it actually does
It uses Shizuku to obtain shell privileges and start the installation from the phone (Android 11 and later).
It handles split APKs and batch installation of several apps.
It offers options such as downgrade, granting runtime permissions or disabling verification.

## How it is wired
```mermaid
flowchart TD
  SG["settings.gradle.kts"] --> AB["app/build.gradle.kts"]
  BG["build.gradle.kts"] --> AB
  LV["gradle/libs.versions.toml"] --> AB
  AB --> SRC["app/src"]
  CR["crowdin.yml"] --> SRC
  FL["fastlane/metadata"] --> CH["CHANGELOG.md"]
```

## Trying it
No command documented. The README points to the download from GitHub or IzzyOnDroid.

## Cost and gotchas
Free, but Shizuku is mandatory; version 13.6.0 does not work on Mediatek devices.
Several installation errors come from Android itself and cannot be bypassed.

## What it is not
Not a way around signature verification. On Android 14 and later, downgrading requires root or an app in test mode.

## Alternatives
- InstallerX Revived: takes over these features and adds more, if simplicity is not enough.

## For you
Skip it for data and MLOps, as it is an Android sideloading utility unrelated to those jobs.
