# 1372Slash/Zenith

> **An Android digital wellbeing app that curbs compulsive scrolling.**

## The problem
Social networks and endless scrolling eat into focus time.
Native limits can be bypassed with one gesture.

## What it actually does
Monitors app and website usage, enforces breaks, delays, limits and schedules.
Adds Pomodoro, bedtime mode, alarms, streaks and levels.
The "store" variant removes the Internet permission; the "full" variant checks for updates on GitHub.

## How it is wired
```mermaid
flowchart TD
  CAT["libs.versions.toml"] --> BLD["app/build.gradle.kts"]
  ROOT["settings.gradle.kts"] --> BLD
  BLD --> SRC["app/src - Kotlin"]
  SRC --> SCH["app/schemas"]
  BLD --> PRO["proguard-rules.pro"]
  FL["fastlane/metadata"] --> STORE["fiches store"]
```

## Trying it
No command documented: clone, open in Android Studio Ladybug or later and run on a physical device.

## Cost and gotchas
Free; broad permissions (usage, overlay, app list, accessibility as an option).
Android may kill the service without a battery optimization exemption.

## What it is not
Not a foolproof parental control.
Not available on iOS.

## Alternatives
None named in the README.

## For you
Skip it on the technical side; possibly a personal focus tool, unrelated to data.
