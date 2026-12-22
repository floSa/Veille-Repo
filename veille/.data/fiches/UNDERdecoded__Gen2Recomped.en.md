# UNDERdecoded/Gen2Recomped

> **Native recreation** in Lua of Pokémon games, fed by the player's ROM.

## The problem
Playing these old games goes through an emulator, which limits touch-ups, mods and comfort. The project rewrites the engine instead.

## What it actually does
The LÖVE2D engine imports a ROM, extracts a data cache from it, then runs maps, scripts and battles. It adds map and save editors, automatic translation, cloud saves and mods. Several generations are in alpha or pre-alpha.

## How it is wired
```mermaid
flowchart TD
  main["main.lua"] --> ui["src/ui"]
  rom["src/import : lecture ROM"] --> cache["data/generated"]
  cache --> world["src/world"]
  script["src/script : VM"] --> world
  mods["mods/"] --> world
  main --> world
```

## Trying it
```bash
scripts/setup.sh --rom "/path/to/Poke Gold.gbc"
scripts/run.sh
```

## Cost and gotchas
You need LÖVE 11.x, Python 3 and your own copy of the cartridge. The project depends on third-party trademarks and games: legal risk is not ruled out.

## What it is not
It is not an emulator and no ROM is provided. It is not affiliated with the site gen1recomp[.]com, which the README declares untrustworthy.

## Alternatives
Gen1Recomp: the original project, limited to the Red, Blue and Yellow versions.

## For you
Skip: a hobby project on third-party intellectual property, with no use in data or MLOps.
