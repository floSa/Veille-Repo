# diasurgical/DevilutionX

> **Modern port of Diablo and Hellfire**, to play again on many platforms.

## The problem
The original game runs poorly on current systems.

## What it actually does
Rewritten engine with fixes and optional comfort features: health and experience bars, widescreen.
Built with CMake for multiple platforms, with Lua for extensions and modding tools.

## How it is wired
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> SRC["Source/"]
  TP["3rdParty SDL2"] --> SRC
  SRC --> EN["Source/engine"]
  SRC --> LUA["Source/lua"]
  SRC --> PL["Source/platform"]
  TE["test/"] --> SRC
```

## Trying it
No command documented in the README: download a release and copy `DIABDAT.MPQ`.

## Cost and gotchas
The original game data is required (or the shareware version `spawn.mpq`).
Sustainable Use licence: code restricted to non-commercial use.

## What it is not
It is not a complete free game, nor a project linked to Blizzard.

## Alternatives
No alternative named in the README.

## For you
Skip it: video game, with no job value.
