# NikkelM/Hades-II-HadesBiomes

> **Mod for Hades II** that brings back the four regions of the first game, for PC players.

## The problem
Hades II does not let you replay Zagreus's route with Melinoë's weapons and powers. This mod adds it to the main game.

## What it actually does
Adds Tartarus, Asphodel, Elysium and the Temple of Styx, with their enemies, bosses, characters, resources, prophecies and cosmetics. A Chaos gate appears at the Crossroads. The Lua scripts patch the game and read data extracted from the original files. Configuration options let you lower the difficulty or make speedrunning easier.

## How it is wired
```mermaid
flowchart TD
  TS["thunderstore.toml"] --> MAIN["src/main.lua"]
  MAIN --> CFG["src/config.lua"]
  MAIN --> SCR["src/Scripts"]
  SCR --> GAME["src/Game"]
  LOV["src/lovely"] --> SCR
  CONT["data/Content"] --> SCR
  PKG["development/Packages"] --> CONT
```

## Trying it
No documented commands: install r2modman, search for "Zagreus' Journey" in the Online tab, then launch with "Start Modded".

## Cost and gotchas
Both Hades and Hades II must be installed, and about 5.5 GB of disk space is needed. Hades 1 mods must be uninstalled beforehand.

## What it is not
It is not an official product: the project is supported by Supergiant Games but not affiliated. Some cheat options unlock content irreversibly.

## Alternatives
No alternative named in the README.

## For you
Skip for a data / AI profile: it is a game mod, interesting only as an example of a Lua modding pipeline.
