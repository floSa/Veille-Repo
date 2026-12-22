# Weiss-UltimateSavior/Tyranor-Next

> Multi-engine **Android visual novel emulator**, for players who own their game files.

## The problem
Each visual novel engine normally requires its own player.

## What it actually does
It detects a game's engine and launches it with a native runtime, web or an external module.
It handles library, cover art, saves and image super-resolution.
The Compose application delegates to the engines in the `engine` folder.

## How it is wired
```mermaid
flowchart TD
  APP["app/src"] --> ENG["engine/src"]
  ENG --> X4["engine/xsystem4"]
  ENG --> X35["engine/xsystem35"]
  ENG --> RS["engine/rust"]
  ENG --> PAT["engine/patches"]
```

## Trying it
```bash
./gradlew assembleDebug --no-daemon
./gradlew testDebugUnitTest --no-daemon
```

## Cost and gotchas
Android 8 and 64-bit ARM. Some engines require external modules or emulators.
The code comes partly from a rewrite by reverse engineering of Tyranor.

## What it is not
No game is provided.
Compatibility depends on the engine version and the game's encryption.

## Alternatives
None named as a replacement.

## For you
Skip, since it is a game emulator unrelated to data.
