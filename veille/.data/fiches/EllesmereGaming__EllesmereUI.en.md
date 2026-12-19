# EllesmereGaming/EllesmereUI

> World of Warcraft addon suite that bundles the whole game interface into twenty modules.

## The problem
Configuring action bars, unit frames and cooldown management separately in WoW is tedious.

## What it actually does
A modular Lua addon: a common core (colors, move mode, per-specialization settings) loads HUD modules (action bars, unit frames, raid frames, cooldown manager, minimap). An options module builds the settings pages. It advertises 20 modules and a single profile. Short README: details not documented here.

## How it is wired

```mermaid
flowchart TD
  A["EllesmereUI.lua"] --> B["EUI_UnlockMode.lua"]
  A --> C["EllesmereUIActionBars"]
  A --> D["EllesmereUIUnitFrames"]
  A --> E["EllesmereUICooldownManager"]
  F["EllesmereUIOptions"] --> A
```

## Trying it
No documented command: installation goes through a download site.

## Cost and gotchas
Free. A license is present but unidentified: to be verified. GitHub issues are closed in favor of external sites; 418 issues remain open.

## What it is not
Not a tool outside the game. Bug tracking no longer happens on GitHub.

## Alternatives
No alternative named.

## For you
Ignore: WoW game interface, foreign to your work.
