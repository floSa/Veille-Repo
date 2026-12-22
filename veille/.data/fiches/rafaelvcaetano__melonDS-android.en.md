# rafaelvcaetano/melonDS-android

> **Android port** of the melonDS emulator for Nintendo DS and DSi consoles.

## The problem
Playing DS games on a phone requires an emulator adapted to touch input and frontends.

## What it actually does
A Kotlin interface around the native C++ core, with JIT and threaded rendering on 64-bit.
It integrates with third-party frontends via intents and handles RetroAchievements.

## How it is wired
```mermaid
flowchart TD
  APP["app/src : UI"] --> SCH["app/schemas"]
  CMK["CMakeLists.txt : coeur natif"] --> APP
  COM["common"] --> APP
  RCH["rcheevos-api"] --> APP
  MS["masterswitch"] --> APP
```

## Trying it
```bash
git clone --recurse-submodules https://github.com/rafaelvcaetano/melonDS-android.git
./gradlew :app:assembleGitHubProdDebug
```

## Cost and gotchas
Free; ROMs must be supplied legally. Building requires the SDK, NDK and CMake.
Performance is very poor on 32-bit devices.

## What it is not
No local multiplayer or DSi SD card for now.
It is not an official melonDS project for all platforms, only the Android port.

## Alternatives
Not documented: the README names no competitor.

## For you
Skip, since this is game emulation with no link to data or AI.
