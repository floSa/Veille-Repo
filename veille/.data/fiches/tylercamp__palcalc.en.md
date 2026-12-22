# tylercamp/palcalc

> **A Windows calculator of Palworld breeding trees based on your save file.**

## The problem
Finding by hand the chain of crossings leading to a specific creature is combinatorial.

## What it actually does
Reads Steam, Xbox or server save files.
Builds multi-generation trees and compares them by inheritance probabilities, not by number of steps.
Estimates duration and locates each creature.
Runs locally, without administrator rights.

## How it is wired
```mermaid
flowchart TD
  SR["SaveReader"] --> UI["PalCalc.UI"]
  GD["GenDB"] --> MDL["Model"]
  MDL --> SV["BreedingSolver.cs"]
  SV --> PR["ResultPruning"]
  SV --> TR["BreedingTree.cs"]
  TR --> UI
```

## Trying it
No documented command. Download and run `PalCalc.UI.exe`.

## Cost and gotchas
Windows and .NET 9 required; antivirus may interfere with the standalone executable.
An Xbox save must first be synced to the PC.

## What it is not
Not a save editor or a cheat: it reads and computes.
Of no interest outside Palworld.

## Alternatives
No alternative repository named in the README.

## For you
Skip it as a tool; the solver with result pruning remains a nice example of combinatorial search.
