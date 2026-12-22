# OpenRA/OpenRA

> **Open source real-time strategy engine** recreating the early Westwood games.

## The problem
The old Command & Conquer and Dune 2000 titles run badly today and are hard to mod.

## What it actually does
Provides a C# engine (actor simulation, networking, rendering, scripting) and playable mods.
Rules are in YAML, missions scripted in Lua.
A dedicated server, a launcher and a command-line tool are built.
The original game files are fetched at installation.

## How it is wired
```mermaid
flowchart TD
  LAU["OpenRA.Launcher"] --> GAME["OpenRA.Game"]
  SRV["OpenRA.Server"] --> GAME
  GAME --> COM["OpenRA.Mods.Common"]
  MODS["mods : YAML et Lua"] --> COM
  CNC["OpenRA.Mods.Cnc"] --> COM
  GAME --> PLT["OpenRA.Platforms.Default"]
```

## Trying it
No command documented in the README; see INSTALL.md and the website.

## Cost and gotchas
Free, GPL-3.0. EA does not endorse or support the project.

## What it is not
Not a general-purpose game engine.
Not an official product; the internal architecture document is flagged as outdated.

## Alternatives
No alternative named in the README.

## For you
Skip for your job, since it is a game; only interesting as a simulation environment to study, with no documented learning interface.
