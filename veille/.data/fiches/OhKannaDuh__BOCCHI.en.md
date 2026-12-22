# OhKannaDuh/BOCCHI

> **Dalamud plugin for assistance and automation** of Occult Crescent, for Final Fantasy XIV players.

## The problem
Following events, reaching chests and repeating fights in the zone takes time.

## What it actually does
Displays FATEs and critical encounters with routes and teleports.
Can play the zone on autopilot: movement, fights, chest hunting, monster farming.
Displays session statistics.

## How it is wired
```mermaid
flowchart TD
  PLG["BOCCHI/Plugin.cs"] --> AUTO["Automator.cs"]
  AUTO --> TRE["TreasureHunterService.cs"]
  AUTO --> MOB["MobFarmerService.cs"]
  AUTO --> WORLD["FateRepository.cs"]
  WORLD --> COM["Data/Zones"]
  TRE --> API["coffer-api/src/index.ts"]
```

## Trying it
No documented shell commands: add the repository URL in Dalamud, then type /bocchi in game.

## Cost and gotchas
Depends on other plugins (vnavmesh, Lifestream, combat rotation). Automating an online game can expose the account; the README says nothing about it.

## What it is not
It is not an official tool of the game.
It is not standalone without the required plugins.

## Alternatives
No alternative named in the README.

## For you
Skip: a video game bot, with no data or AI value and a risk to the account.
