# kitsumed/ShizuCallRecorder

> **Call recorder** for Android without root, via Shizuku, for recent phones.

## The problem
Android blocks call recording by ordinary applications, which otherwise pushes people to root their phone.

## What it actually does
Uses Shizuku to obtain ADB shell permissions and calls hidden Android APIs. Records both sides of a call in stereo, in Opus or AAC, with automatic recording and exclusion rules. VoIP is only supported on a best-effort basis, from Android 14.

## How it is wired
```mermaid
flowchart TD
  A["app/build.gradle.kts"] --> B["app/src"]
  C["android-framework-hidden-stubs"] --> B
  D["libs.versions.toml"] --> A
  E["aboutLibrariesConfig"] --> B
  F["docs/troubleshooting"]
  G["docs SUPPORT"] --> F
```

## Trying it
No documented command. The APK is downloaded (F-Droid or releases), then configuration follows the SUPPORT documentation.

## Cost and gotchas
Shizuku to install and configure. Android 11 remains limited (unlocked screen). Hidden APIs may break with each version or manufacturer skin, and contact filtering may fail.

## What it is not
Neither a legally neutral tool nor a deterministically reliable one: the consent of the other party remains your responsibility, and the application does not notify them.

## Alternatives
None cited in the README.

## For you
Skip: a personal Android utility, with a legal risk and no link to data.
