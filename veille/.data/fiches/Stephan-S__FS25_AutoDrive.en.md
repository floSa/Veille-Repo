# Stephan-S/FS25_AutoDrive

> **Farming Simulator 25 mod** that makes vehicles drive themselves along recorded routes.

## The problem
Repetitive trips between fields and silos eat up play time.
The player has to drive every vehicle.

## What it actually does
Vehicles follow a recorded route graph, with pathfinding and driving tasks.
Routes sync between players and are controlled through a HUD and menus.
A separate course editor is maintained elsewhere.

## How it is wired
```mermaid
flowchart TD
  MD["modDesc.xml"] --> REG["register.lua"]
  REG --> AD["scripts/AutoDrive.lua"]
  AD --> SPEC["Specialization.lua"]
  SPEC --> MOD["scripts/Modules"]
  TASK["scripts/Tasks"] --> MOD
  AD --> EVT["scripts/Events"]
```

## Trying it
```bash
curl -LO https://github.com/Stephan-S/FS25_AutoDrive/releases/latest/download/FS25_AutoDrive.zip
```
The README gives this download link; the `curl` command is not in it.

## Cost and gotchas
Requires Farming Simulator 25.
Optional donations; 73 open tickets.

## What it is not
It is not a real self-driving system: it follows in-game routes.
Prepared intersections and placeables are separate mods.

## Alternatives
No alternative named in the README.

## For you
Skip it: a game mod, with no value for data or AI.
