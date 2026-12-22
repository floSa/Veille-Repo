# AurelioB/ClusterTune

> **Caps the CPU and GPU frequencies of Android handhelds so they run cooler.**

## The problem
Android handheld consoles draw too much power and heat up too much when the game does not need full power.

## What it actually does
Sets the maximum frequency per CPU and GPU cluster, with per-app profiles, a quick tile and an overlay. An experimental Auto Tune lowers the caps according to the target FPS. Through root or the PServer service of AYN and Retroid.

## How it is wired
```mermaid
flowchart TD
  ST["settings.gradle.kts"] --> AP["app/src"]
  ST --> AC["api-contract/src"]
  ST --> TA["test-apps/src"]
  AP --> AC
  TA --> AC
  SC["scripts/detect-soc.sh"] --> AP
  WK["docs/wiki"] --> AC
```

## Trying it
```bash
./gradlew :app:testDebugUnitTest
./gradlew :app:lintDebug
./gradlew :app:assembleDebug
```

## Cost and gotchas
Rooted Android 12+ or a compatible AYN/Retroid console. Changing the limits can affect stability; the Stock profile restores the values. Build with JDK 21.

## What it is not
No undervolting and no governor change. Auto Tune is disabled by default. Developed with the help of an AI, according to the author.

## Alternatives
None cited in the README.

## For you
Skip: hardware tuning for a game console, unrelated to your compute machines.
