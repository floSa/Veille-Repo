# HunterPie/HunterPie

> **An on-screen overlay** for Monster Hunter games, with tracking widgets.

## The problem
The game does not display some combat information, such as damage or status effects.

## What it actually does
Reads the game's memory and displays widgets: monsters, damage, ailments, clock.
Discord presence, automatic saves, quest export.

## How it is wired
```mermaid
flowchart TD
  APP["HunterPie App"] --> UI["HunterPie.UI"]
  APP --> INT["HunterPie.Integrations"]
  INT --> CORE["HunterPie.Core"]
  INT --> PL["HunterPie.Platforms"]
  PL --> NAT["HunterPie.Native"]
  UI --> CORE
```

## Trying it
No documented commands: extract the archive, then run `HunterPie.exe`.

## Cost and gotchas
.NET Desktop Runtime 10. Avoid the Desktop as an install folder.

## What it is not
It is not a content mod nor a tool for other games.

## Alternatives
None cited in the README.

## For you
Skip it, since it is a player tool with no data or AI use.
