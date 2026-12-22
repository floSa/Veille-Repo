# RMC-14/RMC-14

> **Asymmetric multiplayer game inspired by Space Station 13, on Robust Toolbox.**

## The problem
Hosting or creating content for this server requires the engine and the content pack together.

## What it actually does
The shared code feeds server and client in C#.
Prototypes, maps and textures come from `Resources/`.
`RUN_THIS.py` initialises the submodules and downloads the engine.
Unit and integration tests check the whole.

## How it is wired
```mermaid
flowchart TD
  run["RUN_THIS.py"] --> eng["RobustToolbox"]
  eng --> sh["Content.Shared"]
  sh --> sv["Content.Server"]
  sh --> cl["Content.Client"]
  sv --> db["Content.Server.Database"]
  proto["Resources/Prototypes"] --> sh
```

## Trying it
No shell command in the README: clone, run `RUN_THIS.py`, then build the solution.

## Cost and gotchas
Actual requirement: a .NET toolchain to compile.
1,144 open issues.

## What it is not
Not a generic engine: it is the content of one specific server.
Players go through the SS14 launcher, not through this repository.

## Alternatives
No alternative repository named in the README.

## For you
Skip: game development in C#, outside your data and AI scope.
