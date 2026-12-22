# hrydgard/ppsspp

> Cross-platform **PSP emulator** for computers and mobiles, with no BIOS file.

## The problem
PSP games now only run on an old console.

## What it actually does
High-level emulation of the PSP system in C++, with just-in-time compilers for the processor.
OpenGL, Vulkan, Direct3D 11 or software rendering.
Ad hoc multiplayer through relay servers, RetroAchievements and built-in debugger.

## How it is wired
```mermaid
flowchart TD
  UI["UI/"] --> CORE["Core/"]
  CORE --> GPU["GPU/"]
  GPU --> BK["Common/GPU/"]
  UI --> SDL["SDL/"]
  UI --> AND["android/"]
  EXT["ext/"] --> CORE
```

## Trying it
No documented command; build instructions are in the wiki, builds on the official site.

## Cost and gotchas
Free. Games are not provided. Originally announced under GPL 2.0 or later, license not identified by GitHub.

## What it is not
Not a low-level emulator nor a source of games.
Compatibility varies by title.

## Alternatives
None named in the README.

## For you
Ignore: leisure, with no data or MLOps application.
