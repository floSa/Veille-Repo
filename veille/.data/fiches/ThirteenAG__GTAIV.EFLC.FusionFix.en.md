# ThirteenAG/GTAIV.EFLC.FusionFix

> Community patch for GTA IV on PC: bugs, rendering and modern options.

## The problem
The PC port of GTA IV suffers from frame-rate and rendering bugs.
Several effects present on consoles have disappeared from it.

## What it actually does
Injects itself into the game and adds menu options: display, shadows, anti-aliasing, graphics API.
Fixes mission scripts, models, dialogue lines and shaders.
Scripts compile shaders, GXT text and IMG archives then assemble the release.

## How it is wired
```mermaid
flowchart TD
  SRC["source ixx"] --> R["release.bat"]
  SH["resources shaders"] --> BS["buildshaders.bat"]
  BS --> R
  GXT["source/gxt"] --> GC["GXTCompiler"]
  GC --> R
  PM["premake5.lua"] --> SRC
```

## Trying it
```bash
WINEPREFIX="$HOME/.steam/steam/steamapps/compatdata/12210/pfx" winecfg
```

## Cost and gotchas
Free, but you must own GTA IV Complete Edition. Under Proton or Wine, force loading of `dinput8.dll`.
Older versions of the game require an additional module.

## What it is not
Not compatible with multiplayer, and derivatives intended for multiplayer are forbidden.
No help is given for illegal copies.

## Alternatives
No alternative named in the README.

## For you
Skip: a video game mod, unrelated to data or AI work.
