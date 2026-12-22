# Tencent-TDS/KuiklyUI

> **Cross-platform UI framework in Kotlin**, for mobile application teams.

## The problem
Maintaining separate interfaces for Android, iOS and HarmonyOS multiplies the work.

## What it actually does
Shared Kotlin code, native rendering per platform, in-house DSL or Compose.
Produces native binaries and dynamic deliverables.
Web and mini programs in beta, macOS in alpha.

## How it is wired
```mermaid
flowchart TD
  AN["core-annotations"] --> KSP["core-ksp"]
  KSP --> CORE["core"]
  AR["core-render-android"] --> CORE
  CORE --> IR["core-render-ios"]
  DEMO["demo"] --> CORE
  APP["androidApp"] --> AR
```

## Trying it
```bash
./2.0_ohos_demo_build.sh
```
Android: open the project in Android Studio and run `androidApp`.

## Cost and gotchas
JDK 17, Android Studio, Xcode and CocoaPods, DevEco Studio for HarmonyOS. License not identified by GitHub.

## What it is not
Not the official Compose: an adapted copy of version 1.7.3, under another package name.

## Alternatives
None named in the README.

## For you
Skip it: cross-platform mobile development, with no value for data or AI.
