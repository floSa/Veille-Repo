# DaleHuntGB/BetterCooldownManager

> **World of Warcraft addon** that customises the cooldown manager, for players.

## The problem
The native cooldown display offers little customisation.

## What it actually does
Skins the borders and text of cooldowns.
Adds resource, cast, spell, item and trinket bars.
Imports and exports profiles, and offers an API to other addons.

## How it is wired
```mermaid
flowchart TD
  TOC["BetterCooldownManager.toc"] --> INIT["Core/Init.xml"]
  INIT --> EVT["Core/EventManager.lua"]
  EVT --> MODS["Modules"]
  EVT --> VIEW["CustomViewers"]
  GUI["Core/GUI.lua"] --> ACE["Libraries/Ace3"]
  GUI --> DEFL["LibDeflate"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
World of Warcraft required. Development has slowed: issues closed and PRs rarely reviewed.

## What it is not
It is not a standalone tool.
Buff bar skinning has not shipped yet.

## Alternatives
No alternative named in the README.

## For you
Skip: game addon, no data or AI use.
