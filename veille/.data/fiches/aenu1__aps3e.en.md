# aenu1/aps3e

> **PS3 emulator** for Android, distributed as a free version and a donation version.

## The problem
PS3 games do not run on a phone without an emulator. The README says no more.

## What it actually does
Going by the description, an Android application built with Gradle. The details of the source code and features are not documented. The README only gives the release links, the FAQ and the build instructions.

## How it is wired
```mermaid
flowchart TD
  SET["settings.gradle"] --> BAK["app/build.gradle.bak"]
  ROOT["build.gradle"] --> BAK
  LIBS["gradle/libs.versions.toml"] --> BAK
  SRC["app/src"] --> BAK
  KEY["testkey.pk8 et testkey.x509.pem"] --> BAK
```

## Trying it
No documented command: rename `app/build.gradle.bak` to `app/build.gradle`, fill in the signing and build with Android Studio on Windows.

## Cost and gotchas
A free version and a paid-by-donation version. The licence is found in file headers and in some folders, to be checked case by case.

## What it is not
It is not a documented project: no compatibility, hardware requirements or game list in the README.

## Alternatives
None cited in the README.

## For you
Skip: game emulation with no data or AI value, and an unclear licence that forbids reusing the code without checking.
