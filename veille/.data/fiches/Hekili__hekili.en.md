# Hekili/hekili

> **A World of Warcraft addon** recommending the next abilities to cast, abandoned since Midnight.

## The problem
Keeping track of the best spell priority in combat, with its cooldowns and resources, is hard.

## What it actually does
Simulates several spells ahead from priority lists taken from SimulationCraft and displays the recommended sequence.
The project has been over since January 20, 2026: Blizzard's new API prevents it from continuing.

## How it is wired
```mermaid
flowchart TD
  TOC["Hekili.toc"] --> CORE["Core.lua"]
  CORE --> STATE["State.lua"]
  STATE --> SCRP["Scripts.lua"]
  PRIO["Priorities/*.simc"] --> SPEC["classes"]
  SPEC --> SCRP
  SCRP --> UIL["UI.lua"]
```

## Trying it
No shell commands: install with an addon manager or by unzipping into `Interface/AddOns`, then type `/hekili` in game.

## Cost and gotchas
Free. No longer works with the current Retail version.

## What it is not
Not a bot: it advises but casts nothing on the player's behalf.
No longer maintained for Retail.

## Alternatives
- None cited in the README as a replacement.

## For you
Skip it: the project is discontinued and concerns a game.
