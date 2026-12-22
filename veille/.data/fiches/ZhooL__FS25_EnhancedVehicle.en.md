# ZhooL/FS25_EnhancedVehicle

> **Farming Simulator 25 mod adding track guidance, differentials and an enriched HUD.**

## The problem
The base game offers neither precise track guidance nor fine control of the drivetrain.

## What it actually does
Locks the heading or the track and computes the lines from the working width.
Adds a parking brake, differential locks and two or four wheel drive switching.
Displays damage, fuel, revs, mass and mileage.

## How it is wired
```mermaid
flowchart TD
  D1["modDesc.xml"] --> D2["Loader.lua"]
  D2 --> L1["FS25_EnhancedVehicle.lua"]
  L1 --> L3["libConfig.lua"]
  L1 --> L2["Event.lua"]
  L1 --> U1["ui HUD.lua"]
  L1 --> U2["ui UI.lua"]
```

## Trying it
No command documented. Download `FS25_EnhancedVehicle.zip` from the repository or the author's site.

## Cost and gotchas
Development stopped and repository archived; no consoles.
The README announces CC BY-NC-SA 4.0 and forbids monetisation, but GitHub detects no licence.

## What it is not
Not a maintained mod: no fixes to expect.
In multiplayer, consumption and temperature are wrong outside the host.

## Alternatives
No alternative repository named in the README.

## For you
Skip: an abandoned game mod, of no technical interest for data or AI.
