# RestedXP/RXPGuides

> **Addon displaying levelling guides in World of Warcraft Classic.**

## The problem
Optimising levelling requires juggling external guides.
The README details nothing more.

## What it actually does
Loads guides per game version and displays them in an in-game window.
Relies on quest and flight databases and on the Ace libraries.
Lets you write your own guides.

## How it is wired
```mermaid
flowchart TD
  TOC["RXPGuides.toc"] --> CORE["RXPGuides.lua"]
  CORE --> LOAD["GuideLoader.lua"]
  LOAD --> GUIDES["Guides"]
  DB["DB"] --> CORE
  CORE --> WIN["GuideWindow.lua"]
  UI["UI/V2"] --> WIN
```

## Trying it
No documented commands in the README.

## Cost and gotchas
You need the game. The licence is not identified; the pricing model is not described in the README.

## What it is not
It is not a bot: it displays guides.
The authoring documentation is on the publisher's site.

## Alternatives
None cited in the README.

## For you
Skip: a game addon with no professional use.
