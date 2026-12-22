# InertSteak/Pokermon

> **Content mod** for Balatro adding Pokémon-inspired jokers, for players.

## The problem
The base game offers a finite number of jokers; fans want new content.

## What it actually does
Adds more than 439 jokers and other elements, with an option to play only with the Pokémon jokers.
`pokermon.lua` loads the definitions via `setup.lua`.
Functions handle evolutions and energy; the lovely files inject the code into the game.
Guest artists can submit sprites.

## How it is wired
```mermaid
flowchart TD
  PM["pokermon.lua"] --> ST["setup.lua"]
  ST --> PJ["pokemon/pokejokers_01.lua"]
  ST --> BL["blinds/pokebossblind.lua"]
  PJ --> PF["functions/pokefunctions.lua"]
  LV["lovely/gameplay_functions.toml"] --> PF
  LC["localization/en-us.lua"] --> PJ
```

## Trying it
No command: download the zip and place it in `Mods\Pokermon`.

## Cost and gotchas
Balatro, Lovely and Steamodded required. Releases may lag behind the code.
Disable pixel art smoothing if loading causes problems.

## What it is not
Neither a standalone game nor an official Pokémon product.

## Alternatives
None named in the README.

## For you
Skip: video game content, unrelated to data or AI.
