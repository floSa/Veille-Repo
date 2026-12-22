# clshortfuse/renodx

> **Toolkit** for graphics mods for DirectX games, built on ReShade add-ons.

## The problem
Changing a game's rendering often requires patching its executable, version by version.
RenoDX goes through ReShade's add-on system to avoid that.

## What it actually does
Replaces shaders, injects buffers, adds overlays, improves swapchains and textures, and writes settings to disk.
Provides a frame rate limiter, a developer kit and a Shader Model 6.0+ decompiler.
Each supported game has its mod in `src/games`, built on shared utilities.

## How it is wired
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> COMP["assemble_shader.cpp"]
  COMP --> SH["src/shaders"]
  UT["src/utils"] --> GM["src/games"]
  SH --> GM
  INC["include/streamline_v1"] --> UT
  TST["test/"] --> UT
  GM --> WEB["src/web"]
```

## Trying it
No command documented. The mods are listed on the project's "Mods" page.

## Cost and gotchas
Free; requires ReShade and a DirectX game. Compatibility is announced as likely, not guaranteed.
119 open issues in the catalogue.

## What it is not
It is neither a game engine nor a universal setting: each title needs its own mod.

## Alternatives
None named in the README.

## For you
Outside data and AI: only interesting if you do graphics rendering or play on PC.
