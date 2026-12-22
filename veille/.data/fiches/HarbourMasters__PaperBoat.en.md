# HarbourMasters/PaperBoat

> A PC port of Paper Mario 64 derived from the decompilation, for players who own the game.

## The problem
The original game only runs on a console or emulator.

## What it actually does
Runs the game natively on Windows, Linux and macOS with DirectX 11, OpenGL or Metal.
Extracts assets from a copy supplied by the player.
Accepts custom `.o2r` or `.otr` assets.

## How it is wired
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> PT["src/port"]
  OS["src/os"] --> PT
  PT --> WO["src/world"]
  WO --> IN["include"]
  VER["ver"] --> TO["tools/splat_ext"]
  TO --> WO
```

## Trying it
No documented commands: download the release, then supply your copy of the game (`chmod +x` on the AppImage if needed).

## Cost and gotchas
You need a US ROM whose SHA1 hash matches the one indicated.

## What it is not
It is not a distribution of the game: no protected content is included.

## Alternatives
No alternative named in the README.

## For you
Skip it: a retro game port, unrelated to data or AI.
