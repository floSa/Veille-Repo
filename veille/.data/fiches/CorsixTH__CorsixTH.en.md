# CorsixTH/CorsixTH

> **Open-source reimplementation of the game Theme Hospital** for current systems.

## The problem
The original game is hard to run on recent machines.

## What it actually does
A C++ engine loads the game logic written in Lua.
The single-player campaign is fully playable, with 4k, zoom, subtitles and a map editor.
Side tools handle level editing, animations and documentation.

## How it is wired
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> SRC["CorsixTH/Src"]
  SRC --> LUA["CorsixTH/Lua"]
  LUA --> BMP["CorsixTH/Bitmap"]
  LUA --> CAMP["CorsixTH/Campaigns"]
  LT["CorsixTH/Luatest"] --> LUA
  LE["LevelEdit"] --> CAMP
```

## Trying it
No documented command. Installers, AppImage, Flatpak and Snap are offered.

## Cost and gotchas
The original game data is mandatory (CD, GOG or EA).

## What it is not
No multiplayer nor competing computer-run hospitals.
It is not an official version of the game.

## Alternatives
None named in the README.

## For you
A game, of no professional interest; only worth reading as an example of embedding Lua in C++.
