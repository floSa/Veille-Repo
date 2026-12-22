# SwagSoftware/KisakCOD

> **Compilable reimplementation of Call of Duty 4, for modders and fans of the game.**

## The problem
Call of Duty 4's code is closed, which limits deep mods.
The game's bugs are no longer fixed at the source.

## What it actually does
Generates Visual Studio solutions for single player, multiplayer and the dedicated server.
Uses the original game files copied next to the binaries.
The author keeps a development blog.

## How it is wired
Simplified diagram based on this note, none supplied.
```mermaid
flowchart TD
  GEN["generate-project.bat"] --> SP["build-sp"]
  GEN --> MP["build-mp"]
  GEN --> DEDI["build-dedi"]
  SP --> BIN["bin - fichiers du jeu"]
  MP --> BIN
  DEPS["deps - DLL binkw32, mss, steam"] --> BIN
```

## Trying it
```bash
generate-project.bat
```
Then open the generated `.sln` files and run from Visual Studio.

## Cost and gotchas
Windows, Visual Studio 2022, CMake 3.16, DirectX SDK 2010 and a paid Steam copy of the game.
Online exploits are possible; the README advises a sandbox.

## What it is not
Not a free game: the original data is required.
Not a cross-platform port.

## Alternatives
None named in the README.

## For you
Skip it: C++ game reverse engineering, unrelated to your topics.
