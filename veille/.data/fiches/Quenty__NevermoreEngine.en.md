# Quenty/NevermoreEngine

> **Monorepo of reusable Luau packages** for developing Roblox games.

## The problem
Every Roblox game rewrites connection cleanup, promises, camera or data saving.

## What it actually does
Publishes 278 packages on npm: Maid, Rx, Binder, Signal, Promise, Octree, Blend, DataStore, Camera.
The packages sync into Roblox with rojo.
CLI tools and Studio plugins connect the command line to Roblox Studio to build, test and deploy.

## How it is wired
```mermaid
flowchart TD
  W["pnpm-workspace.yaml"] --> P1["src/datastore"]
  W --> T1["tools/nevermore-cli"]
  L["lerna.json"] --> P1
  P1 --> P3["src/saveslot"]
  T1 --> T2["tools/studio-bridge"]
  T2 --> G1["studio-bridge-plugin"]
  P2["src/camera"] --> P5["src/metricutils"]
```

## Trying it
```bash
npm install @quenty/maid
```

## Cost and gotchas
Free, MIT. Requires Roblox Studio and rojo. Packages close to a complete game feature are hard to copy outside the ecosystem.

## What it is not
Not a game engine despite its name. Not usable as JavaScript packages: the code is in Luau.

## Alternatives
None named in the README.

## For you
Skip: Roblox development, unrelated to data or AI.
