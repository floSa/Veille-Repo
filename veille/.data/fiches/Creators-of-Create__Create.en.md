# Creators-of-Create/Create

> **Minecraft mod for mechanical automation**, building and decoration, for players.

## The problem
The base game offers few means of building moving machines and processing chains.

## What it actually does
The player assembles moving structures from blocks; the engine captures and moves them while preserving inventories.
Adds kinetic machines, fluid and item processing, package logistics and trains.
Exposes registration and mounted storage APIs.

## How it is wired
```mermaid
flowchart TD
  C["Create.java"] --> B["AllBlocks.java"]
  C --> ST["AllMountedStorageTypes"]
  CT["Contraption.java"] --> SM["MountedStorageManager"]
  CT --> ME["AbstractContraptionEntity"]
  SM --> IS["MountedItemStorage"]
  SM --> FS["MountedFluidStorage"]
```

## Trying it
No documented command; the mod is downloaded from Curseforge or Modrinth.

## Cost and gotchas
Free, but requires Minecraft and Java. More than 1,300 open issues in the catalog.

## What it is not
Not the Fabric port, which lives separately.
The README is almost empty: the documentation is elsewhere.

## Alternatives
None named as a repository in the README.

## For you
A game mod, outside any professional data use.
