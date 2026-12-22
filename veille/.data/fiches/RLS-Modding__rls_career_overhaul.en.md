# RLS-Modding/rls_career_overhaul

> **Career mod for BeamNG.drive, for players wanting jobs, races and a garage.**

## The problem
The original career mode offers little activity and progression.

## What it actually does
Replaces the career with its own map, saves and economy.
Adds deliveries, taxi, police, races, dealerships, auctions and workshops.
Imports an old career as a copy without touching the original.
The Lua logic reads JSON data and feeds a Vue interface.

## How it is wired
```mermaid
flowchart TD
  S["scripts modScript.lua"] --> LG["lua/ge"]
  LG --> LV["lua/vehicle"]
  LG --> GP["gameplay/overhaul"]
  GP --> LVL["levels/rls_west_coast"]
  LG --> MM["ui/modModules"]
  MM --> UI["ui/ui-vue"]
```

## Trying it
No documented commands. Download `rls_career_overhaul_v2.8.0.zip` and place it, still zipped, in the `mods` folder.

## Cost and gotchas
Requires the BeamNG.drive game, version 0.40.3 targeted; back up before updating.
AGPL-3.0 licence with an additional BeamNG permission; some files keep their own licence.

## What it is not
Not an official product of BeamNG GmbH.
Importing careers without the original mod is not supported.

## Alternatives
No alternative repository named in the README.

## For you
Skip: a video game mod with no use for data or AI work.
