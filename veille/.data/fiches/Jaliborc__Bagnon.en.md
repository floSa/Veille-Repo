# Jaliborc/Bagnon

> **World of Warcraft addon that merges all bags into a single window.**

## The problem
The original bags are scattered.
Finding an item across characters is tedious.

## What it actually does
Single window for inventory, bank, Void Storage and guild bank.
Search, sorting, highlighting and counting in tooltips.
Configurable appearance and behaviour, with an API for plugins.

## How it is wired
```mermaid
flowchart TD
  TOC["Bagnon.toc"] --> XML["main.xml"]
  XML --> FR["frame.lua"]
  FR --> TITLE["title.lua"]
  FR --> SEARCH["searchBar.lua"]
  DEF["defaults.lua"] --> CFG["config.lua"]
  CFG --> FR
  SK["skins.lua"] --> FR
```

## Trying it
No command documented in the README.

## Cost and gotchas
You need the game. No declared license.

## What it is not
It is not a tool outside the game.
The code cannot be freely reused for lack of a license.

## Alternatives
Bagnonium: cited for an appearance close to the original interface.

## For you
Skip: game addon.
