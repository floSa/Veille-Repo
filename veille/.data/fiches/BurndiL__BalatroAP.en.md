# BurndiL/BalatroAP

> **Balatro mod** that connects it to Archipelago, for multi-game runs with shuffled items.

## The problem
Balatro cannot take part in an Archipelago Multi World.

## What it actually does
Locks jokers, vouchers, packs and consumables, unlocked by the items received.
The checks are bosses beaten by deck and stake, plus shop purchases.
Adds bonuses and traps configurable in YAML.

## How it is wired
```mermaid
flowchart TD
  L["lovely.toml"] --> AP["ap_connection.lua"]
  AP --> LIB["lua-apclientpp"]
  AP --> R["randomizer.lua"]
  R --> ST["stake.lua"]
  AP --> UI["UIdefinitions.lua"]
  UI --> LOC["localization"]
```

## Trying it
No installation command: you copy `BalatroAP.zip` into the Mods folder. Under Proton, if needed:
```bash
export PROTON_VERSION='Proton Experimental'
```

## Cost and gotchas
The Steam version of Balatro, Steamodded and Lovely required.
Back up your saves first.

## What it is not
Not standalone multiplayer: you need a server and an Archipelago game.

## Alternatives
Not documented.

## For you
Skip: a game mod, unrelated to data or AI.
