# wofsauge/External-Item-Descriptions

> **A mod** showing item descriptions in The Binding of Isaac: Rebirth, for players.

## The problem
The effects of the game's items are not explained during a run.
You have to consult a wiki on the side.

## What it actually does
Displays descriptions of items, trinkets, cards, pills and some rooms.
Shows type, charges, transformations and Bag of Crafting recipes; extra details require REPENTOGON.
Supports more than 17 languages, an API for other mods and display toggled with F2.

## How it is wired
```mermaid
flowchart TD
  A["main.lua"] --> B["eid_config.lua"]
  A --> D["features/eid_data.lua"]
  A --> E["features/eid_language_manager.lua"]
  A --> G["features/eid_bagofcrafting.lua"]
  E --> I["descriptions/rep/en_us.lua"]
  A --> M["resources/gfx"]
```

## Trying it
No command documented: subscribe on the Steam Workshop, or install the mod manually.

## Cost and gotchas
Free, but the game and its DLCs are required. Separate versions exist depending on the DLCs owned.
No license declared: code reuse to be checked.

## What it is not
Not a content mod: it adds no items.
Not usable outside the game.

## Alternatives
None named in the README.

## For you
Skip: a video game mod in Lua, no value for data or AI work.
