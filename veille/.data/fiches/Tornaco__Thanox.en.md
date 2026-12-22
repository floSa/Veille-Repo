# Tornaco/Thanox

> **Android system manager enabled through Xposed, Magisk or Shizuku, for advanced users.**

## The problem
Android leaves little control over app behaviour without system tools.

## What it actually does
Judging from the code, an app relies on feature modules and a module that hooks into the Android framework.
Profiles are provided in files/profile.
Android 16 is supported.
The README does not detail the features.

## How it is wired
```mermaid
flowchart TD
  APP["android/app"] --> MOD["android/modules"]
  MOD --> FW["android/android_framework"]
  MOD --> AP["android/annotation_processors"]
  FW --> TP["android/third_party"]
  PROF["files/profile"] --> APP
  GR["android/build.gradle.kts"] --> APP
```

## Trying it
No command documented.

## Cost and gotchas
Activation via Xposed (LSP recommended), Shizuku with fewer features, or Magisk which is no longer maintained.
Modifying the system exposes the phone to instability.

## What it is not
Not an app that works fully without privileged access. The documentation is external to the README.

## Alternatives
No alternative named in the README.

## For you
Skip, since this is Android customisation with no link to data or AI.
