# OpenRCT2/OpenRCT2

> **Open source reimplementation** of RollerCoaster Tycoon 2, for players on modern platforms.

## The problem
The original game, written in x86 assembly, is poorly suited to current systems and hardly extensible.

## What it actually does
The engine handles scenarios, sandbox, editing and cooperative multiplayer.
Player actions modify the park state, which is then rendered by several graphics engines.
A scripting engine loads plug-ins, and replays are supported.

## How it is wired
```mermaid
flowchart TD
  IN["InputManager.cpp"] --> WM["WindowManager.cpp"]
  WM --> AR["GameActionRunner.cpp"]
  AR --> GS["GameState.cpp"]
  OM["ObjectManager.cpp"] --> GS
  SE["ScriptEngine.cpp"] --> GS
  GS --> DE["Drawing Engine"]
```

## Trying it
No documented command: install from the website, Flathub or a distribution package.

## Cost and gotchas
The game requires the original RollerCoaster Tycoon 2 files, to be bought on Steam or GOG.
GPL-3.0 licence to respect in case of reuse.

## What it is not
It is not a free standalone game.
Nor a general-purpose simulator reusable as is.

## Alternatives
- OpenTTD/OpenTTD: for Transport Tycoon rather than amusement parks.
- OpenLoco/OpenLoco: for Locomotion by the same author.
- OpenRA/OpenRA: for the Red Alert strategy game.

## For you
Skip: it is a game, adding nothing to data or AI apart from a possible undocumented experimentation ground.
