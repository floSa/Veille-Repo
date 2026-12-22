# HarbourMasters/Shipwright

> **A PC port** of Ocarina of Time, for players who own a legally acquired ROM.

## The problem
The original game is tied to its console: resolution, controls and modding are limited.
This port runs it natively on a computer.

## What it actually does
Builds on the OoT decompilation and the libultraship library, which mimics libultra.
Extracts assets from the supplied ROM into an .o2r archive.
DirectX 11, OpenGL or Metal rendering, and asset mods in .otr.
Save states, fullscreen and text-to-speech.

## How it is wired
```mermaid
flowchart TD
  CMK["CMakeLists.txt"] --> SRC["soh/src"]
  CMK --> SOH["soh/soh"]
  CMK --> CM2["soh/CMake"]
  SOH --> SRC
  SRC --> INC["soh/include"]
  ROM["ROM utilisateur"] --> SOH
```

## Trying it
```bash
chmod +x soh.appimage
./soh.appimage
```
Download the release from Releases first; on Windows, extracting the zip is enough.

## Cost and gotchas
Free, but you need your own ROM of a supported version, verifiable by SHA1 hash.
License not identified by GitHub; no protected assets are provided.

## What it is not
It is not an emulator, nor a complete game delivered ready to play.
The project does not tolerate piracy, and continuous integration builds may crash.

## Alternatives
Not documented in the README.

## For you
Skip it: a retro hobby unrelated to data or AI, with a legal framework tied to owning the game.
