# survovoaneend/All-In-Jest

> **Large Balatro mod** adding jokers, decks, blinds and a new type of consumable cards.

## The problem
Balatro players want lots of new content close to the spirit of the base game.

## What it actually does
Adds 600 jokers, 4 decks, 14 vouchers, 90 boss blinds, 42 tags and astral cards.
Each Lua element relies on shared mechanics in `Utils`.
lovely toml files inject the changes into the game code.

## How it is wired
```mermaid
flowchart TD
  MAN["manifest.json"] --> JOK["Items/Jokers"]
  JOK --> UF["Utils/features"]
  BLD["Items/Blinds"] --> UF
  UF --> UH["Utils/hooks.lua"]
  UH --> LOV["lovely toml"]
  LOC["localization"] --> JOK
```

## Trying it
No command documented; the README refers to the wiki.

## Cost and gotchas
You must own Balatro. Rare interactions can still produce bugs. No license.

## What it is not
It is neither a standalone game nor an official product.
The content figures concern the announced version 0.7.2.

## Alternatives
No alternative named in the README.

## For you
Skip: a card game mod with no professional application.
