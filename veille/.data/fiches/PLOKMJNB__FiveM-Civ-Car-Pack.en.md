# PLOKMJNB/FiveM-Civ-Car-Pack

> **Civilian car pack to install on a FiveM server, for its administrators.**

## The problem
Adding dozens of vehicles one by one to a game server means finding, converting and declaring each model.

## What it actually does
Gathers car models made by various authors, with their spawn code and a link to the original. `fxmanifest.lua` declares the models and data; side files plug them into vMenu, an SQL database or a spawner.

## How it is wired
```mermaid
flowchart TD
  FX["fxmanifest.lua"] --> STREAM["stream/"]
  FX --> DATA["data/"]
  FX --> SRV["server.lua"]
  NAMES["vehicle_names.lua"] --> SRV
  DATA --> VMENU["example_vmenu_addons.json"]
  SH["shared.lua"] --> SQL["vehicle.sql"]
```

## Trying it
No documented commands: the README points to a wiki page for installation.

## Cost and gotchas
Free. You need a FiveM server, and must update vMenu's `addons.json` with all the names. The rights to the third-party models are not specified.

## What it is not
These are not the maintainer's own creations. It is not software, and without a licence redistribution remains unclear.

## Alternatives
None named in the README.

## For you
Skip, since these are game assets with no licence, no push since 2024 and no value for data.
