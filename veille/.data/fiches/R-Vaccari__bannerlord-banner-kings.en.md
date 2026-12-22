# R-Vaccari/bannerlord-banner-kings

> **Mod and framework** for Bannerlord adding management systems inspired by Crusader Kings.

## The problem
The base game offers little depth outside combat: economy, titles, education.
Modders also lack reusable systems.

## What it actually does
It heavily modifies the economy and adds education, titles, population, religions and languages.
It also serves as a dependency for other mods, such as Banner Kings: Cultures Expanded.
Behaviours react to game events and feed Managers displayed by `UI/`.
It changes neither the map, the factions nor the troops.

## How it is wired
```mermaid
flowchart TD
MOD["_Module/SubModule.xml"] --> CFG["BannerKingsConfig.cs"]
CFG --> MGR["Managers/"]
BEH["Behaviours/"] --> MGR
MGR --> MDL["Models/"]
MGR --> UI["UI/ BannerKingsScreen"]
CHEAT["BannerKingsCheats.cs"] --> MGR
```

## Trying it
No documented commands: installation is described on a page linked from the README.

## Cost and gotchas
You need the game Mount & Blade: Bannerlord; the mod is optimised for a new campaign.
Support goes through Discord, with no guarantee. Last push in January 2025.

## What it is not
Not a map, faction or troop mod.
The wiki is declared unfinished.

## Alternatives
None named in the README.

## For you
Skip, since it is a C# game mod unrelated to data, AI or MLOps.
