# Steamodded/smods

> Mod **loader** and Lua API for the game Balatro, aimed at modders and players.

## The problem
Balatro offers no extension point for adding cards, mechanics or text.

## What it actually does
lovely patches inject the loader into the game.
The preflight phase loads the mods, then `src/core.lua` exposes game objects, interface and utilities.
A mod is a file or folder dropped into Mods.

## How it is wired
```mermaid
flowchart TD
  LOV["lovely/*.toml"] --> PRE["src/preflight"]
  PRE --> CORE["src/core.lua"]
  CORE --> GO["src/game_object.lua"]
  CORE --> UI["src/ui.lua"]
  CORE --> LIBS["libs"]
  UI --> LOC["localization"]
```

## Trying it
No command in the README: follow the linked installation instructions, then drop mods into Mods.

## Cost and gotchas
Free, but you need to own Balatro. The documentation is stated to be incomplete.

## What it is not
Not a mod in itself nor a product of the game's publisher.
Without Balatro it is useless.

## Alternatives
Not documented in the README.

## For you
Skip it: game modding tooling, with no data or AI use.
