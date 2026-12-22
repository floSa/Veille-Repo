# tukui-org/ElvUI

> **Addon** that replaces the World of Warcraft interface, aimed at players.

## The problem
The game's original interface does not suit every player.
The README does not detail the need further.

## What it actually does
It is split into three addons declared by `.toc` files.
`ElvUI` loads its modules according to the game version, relying on `ElvUI_Libraries`.
`ElvUI_Options` adds the settings panel.

## How it is wired
```mermaid
flowchart TD
  toc["ElvUI/ElvUI.toc"] --> game["ElvUI/Game"]
  toc --> loc["ElvUI/Locales"]
  game --> lgame["ElvUI_Libraries/Game"]
  ltoc["ElvUI_Libraries.toc"] --> lgame
  otoc["ElvUI_Options.toc"] --> ogame["ElvUI_Options/Game"]
  ogame --> game
```

## Trying it
No command documented in the README.

## Cost and gotchas
You need the World of Warcraft game.
A licence exists but is not identified by GitHub: read it before any reuse.

## What it is not
It is not standalone software: it only works inside the game.
It is not a UI library reusable elsewhere.

## Alternatives
No alternative named in the README.

## For you
Skip: it is a Lua game addon, unrelated to data or MLOps.
