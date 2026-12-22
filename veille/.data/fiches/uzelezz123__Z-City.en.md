# uzelezz123/Z-City

> **A Garry's Mod addon** that overhauls damage and controls, with a weapon base and a game mode.

## The problem
Garry's Mod's base damage model is too simple for its creators.

## What it actually does
The `zcity` mode relies on `lua/homigrad` and `lua/weapons`.
Weapons trigger entities and visual effects.
A Glide subsystem handles vehicles.

## How it is wired
```mermaid
flowchart TD
  GM["gamemodes/zcity"] --> HG["lua/homigrad"]
  GM --> WEAP["lua/weapons"]
  HG --> WEAP
  WEAP --> ENT["lua/entities"]
  WEAP --> EFF["lua/effects"]
  WEAP --> GL["lua/glide"]
```

## Trying it
No command documented; stable version on the Steam Workshop.

## Cost and gotchas
You need Garry's Mod. AGPL-3.0, and a compiled module is bundled in `lua/bin`.

## What it is not
It is not a standalone game.
The repository may differ from the stable Workshop version.

## Alternatives
No alternative named in the README.

## For you
Skip: a game mod, nothing for data or AI.
