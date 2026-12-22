# zeldaret/botw

> **Ongoing decompilation** of Zelda Breath of the Wild (Switch), for reverse engineers.

## The problem
Understanding and documenting the game's inner workings requires reconstructing its code.

## What it actually does
Reconstructs the game's code (version 1.5.0) in C++, to study it, hunt glitches and document.
CSV files and scripts track progress.
No asset is included: you cannot play with it.

## How it is wired
```mermaid
flowchart TD
  TC["ToolchainNX64.cmake"] --> C["CMakeLists.txt"]
  C --> G["src/Game"]
  C --> K["src/KingSystem"]
  C --> L["lib/hkStubs"]
  D["uking_functions.csv"] --> P["count_misordered_functions.py"]
```

## Trying it
No command documented; the README refers to botw.link.

## Cost and gotchas
Free, no declared license. NX64 toolchain needed according to the architecture.
The legal status of a decompilation needs assessing.

## What it is not
Not a port or a playable game.
Not finished.

## Alternatives
None named in the README.

## For you
Skip it: a game reverse engineering project, with no data / AI use and a very short README.
