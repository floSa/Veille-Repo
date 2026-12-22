# HarbourMasters/Lighthouse

> **A PC port of Banjo-Kazooie with multiplayer and a randomizer, for players who own the ROM.**

## The problem
Otherwise, playing Banjo-Kazooie on PC requires an emulator, without added languages or built-in mods.
The original N64 game has neither online multiplayer nor a randomizer.

## What it actually does
The game's decompiled code runs on a `src/port` layer that replaces the N64 hardware, built with CMake.
Assets are extracted from the user-supplied ROM into a `bk.o2r` archive.
It loads romhacks, language packs and custom assets, rendering with DirectX 11, OpenGL or Metal.

## How it is wired
```mermaid
flowchart TD
  C2["src/core2 - logique de jeu"] --> C1["src/core1 - audio et base"]
  LEVELS["src/CCW et src/RBB - niveaux"] --> C2
  ULTRA["lib/ultralib - SDK N64"] --> C1
  PORT["src/port - Engine.cpp"] --> C2
  ASSETS["port/ - modèles et polices"] --> PORT
  CMAKE["CMakeLists.txt"] --> PORT
```

## Trying it
No installation commands in the README: download a release, run the executable and pick your ROM. To launch a romhack directly:
```bash
./Lighthouse.exe -hack jiggies-of-time
```

## Cost and gotchas
Free, but a supported copy of the game in `.z64` format is mandatory; check its SHA-1.
Most of the supported romhacks have not been thoroughly tested.

## What it is not
Not a turnkey game: no protected content is distributed.
Not a general-purpose N64 emulator.

## Alternatives
None named in the README.

## For you
Skip it for data and AI: it is a game port, useful only as a C decompilation curiosity.
