# OpenStarbound/OpenStarbound

> **Modified version of the Starbound engine**, with fixes and new features, for players.

## The problem
The original game keeps bugs and limits that mods alone do not fix.

## What it actually does
Moves lighting off the main thread, adds Lua scripts on assets, positional voice chat, commands and bug fixes. Clients and servers are separate from the original game.

## How it is wired
```mermaid
flowchart TD
  CM["source/CMakeLists.txt"] --> V["source/vcpkg.json"]
  EX["source/extern"] --> C["source/core"]
  C --> G["source/game"]
  G --> F["source/frontend"]
  LU["doc/lua"] --> G
  CM --> TC["toolchains"]
```

## Trying it
```bash
cmake --preset=linux-release
cmake --build --preset=linux-release
```
Otherwise, download the latest stable version or the Windows installer.

## Cost and gotchas
You must own Starbound and copy `packed.pak`. Compilation goes through CMake 3.23+ and vcpkg.

## What it is not
Not a rewritten engine: the code derives from the game's source code, which the author says they found. No declared licence, so the legal status is very uncertain.

## Alternatives
No alternative named in the README for this engine.

## For you
Skip: a video game built on code of dubious origin, not to be reused.
