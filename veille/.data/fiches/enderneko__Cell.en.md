# enderneko/Cell

> **Raid frames addon for World of Warcraft, mostly useful to healers.**

## The problem
The stock group frames offer few settings.
Healers need to see debuffs quickly.

## What it actually does
Layouts by specialization, adjustable appearance, click-casting with keyboard and mouse.
Built-in or custom indicators, debuff priorities and raid tools.
Code snippets extend the behavior.

## How it is wired
```mermaid
flowchart TD
  CORE["Core.lua"] --> MF["RaidFrames/MainFrame.lua"]
  MF --> RF["Groups/RaidFrame.lua"]
  RF --> UB["UnitButton.lua"]
  UB --> IND["Indicators/Base.lua"]
  UB --> DEB["RaidDebuffs"]
  OPT["Modules/OptionsFrame.lua"] --> CORE
```

## Trying it
No documented shell command; in game, `/cell` shows the help.

## Cost and gotchas
Free. The README advises disabling code snippets if problems occur.

## What it is not
It is not a tool outside the game.
Some feature requests are refused by design choice.

## Alternatives
No repository named; CompactRaid, Grid2, Aptechka and VuhDo are cited as inspirations.

## For you
Skip it: a game addon, with no professional use.
