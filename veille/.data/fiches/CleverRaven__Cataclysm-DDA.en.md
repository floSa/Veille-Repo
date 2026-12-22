# CleverRaven/Cataclysm-DDA

> **Turn-based post-apocalyptic survival game, in a procedurally generated world.**

## The problem
This is a game: it answers the desire for a very detailed survival simulation.

## What it actually does
Generates a persistent world, then a turn loop applies actions, combat, crafting, vehicles, NPCs and weather. Terminal and graphical versions, mods supported.

## How it is wired
```mermaid
flowchart TD
  MM["main_menu.cpp"] --> UI["ui_manager.cpp"]
  UI --> T["do_turn.cpp"]
  T --> MAP["map.cpp"]
  T --> C["melee.cpp"]
  T --> SG["savegame.cpp"]
  MOD["mod_manager.cpp"] --> MAP
```

## Trying it
```bash
sudo apt install cataclysm-dda-curses cataclysm-dda-sdl
```

## Cost and gotchas
Free. The README announces CC BY-SA 3.0, with some files under other licenses.

## What it is not
Not a generic engine nor a documented simulation environment for agents. The built-in tutorial may not work.

## Alternatives
None named in the README.

## For you
Leisure only, unrelated to data or AI work.
