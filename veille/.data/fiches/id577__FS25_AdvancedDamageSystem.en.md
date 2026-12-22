# id577/FS25_AdvancedDamageSystem

> **Farming Simulator 25 mod that simulates vehicle wear, breakdowns and maintenance.**

## The problem
The game's built-in damage system is resolved by a one-click repair, with no planning or consequences.

## What it actually does
Splits each vehicle into systems (engine, transmission, hydraulics, cooling, etc.) with a condition and a stress level. Breakdowns appear according to use: overload, cold engine, wheel slip. Maintenance takes time; battery, alternator and temperature are simulated. Console commands serve for debugging.

## How it is wired
The code excerpts were not available, so the links remain cautious.
```mermaid
flowchart TD
  PLAYER["Joueur"] --> VEH["Véhicule"]
  VEH --> SPEC["ADS_Specialization.lua"]
  SPEC --> BRK["ADS_Breakdowns.lua"]
  VEH --> THERM["ADS_Thermal.lua"]
  PLAYER --> WORK["ADS_WorkshopDialog.lua"]
  WORK --> MAIN["ADS_Main.lua"]
```

## Trying it
No installation command documented. In game, the console offers for example:
```bash
ads_debug
ads_listBreakdowns
```

## Cost and gotchas
You need to own Farming Simulator 25. Mod under development: back up your savegame before using it.

## What it is not
It is neither a tool outside the game nor a validated mechanical simulation. Some mechanics are still changing.

## Alternatives
None named in the README.

## For you
Skip, because it is a game mod: its breakdown rules are not real predictive maintenance data.
