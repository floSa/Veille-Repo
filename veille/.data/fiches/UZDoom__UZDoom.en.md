# UZDoom/UZDoom

> Modern port of DOOM, a continuation of ZDoom and GZDoom, for players and modders.

## The problem
The original engine no longer suits current machines or advanced mods.

## What it actually does
Adds high resolution, dynamic lights, 3D floors and extended modding.
OpenGL or Vulkan rendering.
Built with CMake for Linux, Windows and macOS.

## How it is wired
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> C["src/common"]
  CM --> ZM["ZMusic"]
  P["src/playsim"] --> GD["src/gamedata"]
  P --> R["src/rendering"]
  R --> ZV["ZVulkan"]
  GD --> W["wadsrc"]
```

## Trying it
No command documented; build instructions in the repository wiki.

## Cost and gotchas
Free, GPLv3 or later according to the README. The DOOM game data has to be supplied (not specified here).

## What it is not
Not the game itself: an engine.

## Alternatives
- GZDoom: the project UZDoom continues.
- ZDoom: the original engine.

## For you
Skip: a game engine, out of scope.
