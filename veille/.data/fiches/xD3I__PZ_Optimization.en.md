# xD3I/PZ_Optimization

> **Class overrides to smooth out Project Zomboid, with a reproducible benchmark.**

## The problem
The game stutters when driving, during storms or facing a horde.

## What it actually does
Replaces classes through a Java agent without modifying `projectzomboid.jar`, each change having its own switch.
Adds voxel lighting and graphics options.
The author measures up to 107 then 663 frames per second on a high-end machine.
Refuses to apply to another revision of the game.

## How it is wired
```mermaid
flowchart TD
  OVR["src/overrides"] --> OPT["src/pzopt"]
  LUA["src/lua"] --> OPT
  OPT --> BLD["scripts/build.sh"]
  BLD --> INS["install.sh et install.ps1"]
  INS --> LAU["launcher"]
  HAR["harness"] --> LAU
```

## Trying it
```bash
curl -fsSL https://github.com/xD3I/PZ_Optimization/releases/latest/download/install.sh | bash
```

## Cost and gotchas
A Steam launch option is required on Windows and macOS, to be removed before uninstalling or the game no longer starts.
The script is run from the Internet; mods and multiplayer untested.

## What it is not
Not a simple Workshop mod: subscribing alone is not enough.
The overridden sources derive from the game's jar and no license is declared.

## Alternatives
No alternative repository named in the README.

## For you
Worth watching for the method: profiling, p99 and a benchmark replayed every day carry over to an inference benchmark.
