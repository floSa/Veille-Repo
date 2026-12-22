# lord-ruby/Entropy

> **Balatro mod** focused on inverted consumables, for players who want to expand the game.

## The problem
Balatro's base content eventually becomes repetitive.

## What it actually does
Adds jokers, inverted cards, decks, stakes, tags and vouchers.
`lib/loader.lua` loads the definitions, lovely patches modify the game and `compat/` hooks up other mods.

## How it is wired
```mermaid
flowchart TD
  LOV["lovely/core.toml"] --> ENT["Entropy.lua"]
  ENT --> LDR["lib/loader.lua"]
  LDR --> JOK["items/jokers"]
  LDR --> INV["items/inversions"]
  LDR --> COMP["compat/compat_loader.lua"]
  JOK --> LOC["localization/en-us.lua"]
```

## Trying it
No documented command.

## Cost and gotchas
You need Balatro and the SpectralLib library.

## What it is not
Not a mod faithful to the original game: the author calls it close, but chaotic.
Installation is barely documented.

## Alternatives
Not documented.

## For you
Skip it: a game mod unrelated to data or AI.
