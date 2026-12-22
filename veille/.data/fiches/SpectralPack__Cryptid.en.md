# SpectralPack/Cryptid

> **Unbalanced mod** for the game Balatro, adding jokers and cards for players who want excess.

## The problem
Once Balatro is mastered, the original content can grow tiresome.

## What it actually does
Adds jokers, spectral cards, vouchers and packs defined in `items`.
Themed option sets let you enable or disable additions.
Injects itself into the game code with lovely patches and requires Steamodded and Amulet.

## How it is wired
```mermaid
flowchart TD
  JSON["Cryptid.json"] --> MAIN["Cryptid.lua"]
  CFG["config.lua"] --> MAIN
  MAIN --> ITEMS["items/"]
  MAIN --> LOV["lib/overrides.lua"]
  TOML["lovely/*.toml"] --> LOV
  ITEMS --> LOC["localization/"]
```

## Trying it
No command in the README. You install the mod like Steamodded, in `Mods/Cryptid`.

## Cost and gotchas
Requires Balatro, Steamodded and Amulet. Avoid nested folders. Changing Amulet's number system prevents loading a run in progress.

## What it is not
Not a standalone game nor a balanced mod, and that is deliberate. Infinite score bugs most often come from Amulet according to the README.

## Alternatives
None named in the README.

## For you
Skip: a gaming hobby, unrelated to data or MLOps.
