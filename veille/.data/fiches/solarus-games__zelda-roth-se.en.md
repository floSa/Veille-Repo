# solarus-games/zelda-roth-se

> **Remake of a Zelda fangame** with the Solarus engine, for players and game creators.

## The problem
The original 2006 C++ game relied on its own custom code.
Solarus creators lack complete script examples.

## What it actually does
Replays the adventure on Solarus, in French and English.
Scripts all the weapons: hammer, grappling hook, bow, fire and ice rods.
Handles dungeon rooms with restoration of enemies and pots.

## How it is wired
```mermaid
flowchart TD
  M1["data/main.lua"] --> J1["data/maps"]
  J1 --> J2["data/enemies"]
  J1 --> J3["data/items"]
  J2 --> R1["data/sprites"]
  J1 --> R2["data/sounds"]
  K1["CMakeLists.txt"] --> K2["make_quest_package"]
```

## Trying it
No command documented in the README: you need Solarus to play.

## Cost and gotchas
Archived repository, last push in 2018. No license declared, and the Zelda universe belongs to a third party.

## What it is not
It is not an official game.
It is neither a maintained project nor the Solarus engine.

## Alternatives
No alternative named in the README.

## For you
Skip: an archived Lua game, unrelated to data or AI.
