# mzzvxm/LARecomp

> **Static Windows recompilation of Midnight Club Los Angeles, for owners of the game.**

## The problem
The game is locked on Xbox 360 at 30 frames per second, and unlocking it under an emulator doubles its speed.

## What it actually does
Translates the PowerPC code into native C++ through the ReXGlue SDK. Feeds the simulation with the actual frame time, adds a settings menu, an ISO installer, save import and a mod loader. A few rendering and video defects remain known.

## How it is wired
```mermaid
flowchart TD
  MAN["larecomp_manifest.toml"] --> MC["src/mc_engine"]
  CFG["larecomp_config.toml"] --> MC
  MC --> GPU["src/gpu"]
  GPU --> GFX["src/native_gfx"]
  GFX --> SHP["src/shaderpack"]
  SET["src/settings"] --> MC
```

## Trying it
```bash
git submodule update --init --recursive
cmake --preset win-amd64-relwithdebinfo .
cmake --build out/build/win-amd64-relwithdebinfo
```

## Cost and gotchas
ReXGlue SDK 0.10.0, Clang, Ninja, CMake and the files from your copy of the game. The maintainer does not yet allow reuse of their functions.

## What it is not
It is not the game: no data from the disc is supplied. It is not a generic recompilation tool.

## Alternatives
None retained: Xenia is cited as an emulator, with no repository named.

## For you
Skip it, since it is a game port without an open license, unrelated to data or MLOps.
