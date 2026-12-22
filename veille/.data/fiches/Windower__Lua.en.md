# Windower/Lua

> **Official Lua addons** for Windower v4, for Final Fantasy XI players.

## The problem
The game does not natively offer certain equipment, combat or inventory aids.

## What it actually does
Gathers the official addons, each in its folder under `addons/`.
Shared libraries read packets, resources, configuration and display.
It includes GearSwap, battlemod, scoreboard and organizer.

## How it is wired
```mermaid
flowchart TD
  A["definitions/libs.lua"] --> B["addons/libs/packets.lua"]
  B --> C["addons/GearSwap"]
  B --> D["addons/battlemod"]
  E["addons/libs/config.lua"] --> F["addons/scoreboard"]
  G["addons/addons.xml"] --> C
```

## Trying it
No command documented. The addon writing guide is on dev.windower.net.

## Cost and gotchas
The addons run in Windower v4 with the game, which has its own cost not covered here.
No licence declared.

## What it is not
It is not Windower itself, nor a project outside this game.
The documentation is elsewhere, on the development wiki.

## Alternatives
None named in the README.

## For you
Outside the data and AI scope, skip as these are scripts specific to a game.
