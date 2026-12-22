# BeamMP/BeamMP

> **Lua mod adding online multiplayer to the game BeamNG.drive.**

## The problem
The mod answers the wish to play BeamNG.drive with others.
It synchronizes vehicles and chat between players.

## What it actually does
A separate launcher starts the game, connects to a server and relays positions, rotations and messages to the Lua mod.
The mod synchronizes vehicle state and displays chat and the player list.
Launcher and server, in C++, are in separate repositories.

## How it is wired
```mermaid
flowchart TD
  NET["MPCoreNetwork.lua"] --> GNET["MPGameNetwork.lua"]
  GNET --> VGE["MPVehicleGE.lua"]
  VGE --> VVE["MPVehicleVE.lua"]
  VVE --> POS["positionVE.lua et velocityVE.lua"]
  VVE --> SYNC["syncedControllers"]
  LOC["locales/translations"] --> UI["ui-vue/mods/BeamMP"]
```

## Trying it
No command documented: download the installer from BeamMP.com, launch the game, pick a server.

## Cost and gotchas
You need to own BeamNG.drive; guest account or BeamMP forum account.
The server is announced as free for non-commercial use.

## What it is not
Not a standalone game.
This repository contains neither the launcher nor the server.

## Alternatives
None named in the README.

## For you
Skip it: a video game mod, with no data or AI use.
