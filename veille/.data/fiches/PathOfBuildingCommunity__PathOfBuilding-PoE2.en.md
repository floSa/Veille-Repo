# PathOfBuildingCommunity/PathOfBuilding-PoE2

> Offline **character planner** for the game Path of Exile 2.

## The problem
Comparing skills, items and the passive tree by hand does not let you estimate damage and survivability.

## What it actually does
Computes offence and defence, breaks down the calculation, manages the passive tree, gems, items and party. Imports characters, looks for upgrades on the trade site and shares builds by code. Written in Lua, with automatic updates.

## How it is wired
```mermaid
flowchart TD
  A["ControlHost.lua"] --> B["TreeTab.lua"]
  A --> C["ItemsTab.lua"]
  B --> D["CalcsTab.lua"]
  C --> D
  D --> E["Modules de calcul"]
  E --> F["Data"]
  C --> G["TradeQuery.lua"]
```

## Trying it
No documented command: installer or portable archive in the releases.

## Cost and gotchas
Free. Unsupported modifiers appear in red and skew the estimates. Read the licence before reuse.

## What it is not
Not an official game tool or a combat simulation: these are theoretical calculations.

## Alternatives
None cited in the README.

## For you
Skip: a player's tool, with no data or AI application.
