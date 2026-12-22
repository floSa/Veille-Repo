# ThirteenAG/WidescreenFixesPack

> **Plugins that add widescreen and fixes to old PC games.**

## The problem
Old games display poorly in widescreen and keep their bugs.

## What it actually does
It provides .asi plugins to copy into the game folder.
Shared code plus one folder per game are built via Premake5.
Textures, text and data accompany the releases.

## How it is wired
```mermaid
flowchart TD
  PM["premake5.lua"] --> SH["source/Shared"]
  SH --> G3["source/GTA3.FusionFix"]
  SH --> GV["source/GTAVC.FusionFix"]
  TEX["textures"] --> DATA["data"]
  G3 --> TOOL["tools/packaging"]
  DATA --> TOOL
```

## Trying it
```bash
premake5 vs2022
```

## Cost and gotchas
Windows and Visual Studio to build; incompatible with XP without recompiling.
The plugins run inside the game process.

## What it is not
Not a game or a launcher: you must own each game. Uninstalling means deleting the files.

## Alternatives
No alternative named in the README.

## For you
Skip, since it is a comfort tweak for old games, unrelated to your job.
