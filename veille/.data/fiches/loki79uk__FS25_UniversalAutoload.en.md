# loki79uk/FS25_UniversalAutoload

> **Farming Simulator 25 mod** that automatically loads pallets, bales and logs onto trailers.

## The problem
Loading pallets and bales by hand in the game takes a long time.
Each trailer has a different loading area.

## What it actually does
It supports pallets, big bags and bales by default, and detects the loading area in the shop.
An interface lets you adjust it before purchase.
In multiplayer, the configuration is saved on the server only.

## How it is wired
```mermaid
flowchart TD
  MD["modDesc.xml"] --> INS["UniversalAutoloadInstaller.lua"]
  INS --> TR["UniversalAutoloadTriggers.i3d"]
  INS --> EV["events"]
  CORE["UniversalAutoload.lua"] --> BB["scripts/BoundingBox.lua"]
  CORE --> TR
  EV --> CFG["UniversalAutoloadDefaults.xml"]
```

## Trying it
No documented command: install from ModHub or the GitHub releases.

## Cost and gotchas
You need the game.
Trailers already present in a save require adjustment in the shop or repurchase, then a restart.

## What it is not
It is not standalone software.
No licence declared: reusing the code is not permitted by default.

## Alternatives
No alternative named in the README.

## For you
Skip it: a game mod unrelated to data or MLOps.
