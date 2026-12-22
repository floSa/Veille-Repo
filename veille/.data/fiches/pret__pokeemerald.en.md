# pret/pokeemerald

> **Decompilation of Pokémon Emerald** that rebuilds the original Game Boy Advance ROM.

## The problem
Modifying or studying a game distributed as a binary is very hard without readable source code.

## What it actually does
Produces `pokeemerald.gba` with an announced sha1 hash.
According to the code: game loop, overworld, scripts, encounters, battles, storage, save and link.

## How it is wired
```mermaid
flowchart TD
  M["main.c"] --> O["overworld.c"]
  O --> S["script.c"]
  O --> W["wild_encounter.c"]
  S --> B["battle_setup.c"]
  W --> B
  B --> BM["battle_main.c"]
  BM --> P["pokemon.c"]
  M --> SV["save.c"]
```

## Trying it
No command in the README; see INSTALL.md.

## Cost and gotchas
No declared license and content from a commercial game: legal risk for any redistribution.

## What it is not
Not a free game or an emulator. No text in the repository authorizes reuse of the code.

## Alternatives
None named in the README.

## For you
Skip it: of reverse engineering and modding interest, unlicensed, so nothing to reuse at work.
