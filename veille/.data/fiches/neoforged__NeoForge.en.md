# neoforged/NeoForge

> Modding **API** for Minecraft, aimed at players and mod authors.

## The problem
Minecraft does not on its own offer the hook points that advanced mods need.
Without a common layer, mods step on each other.

## What it actually does
Provides a modding API installed into the official launcher through an installer.
Judging from the code, patches modify the game, complemented by common and client-side sources.
A test framework and test mods validate the whole.

## How it is wired
```mermaid
flowchart TD
  BG["build.gradle"] --> PR["projects/neoforge"]
  PR --> PA["patches/net"]
  PA --> SM["src/main"]
  SM --> SC["src/client"]
  SM --> CM["coremods/src"]
  TS["tests/src"] --> SM
```

## Trying it
No command documented. Download the installer for your Minecraft version, run it, then pick the created profile.

## Cost and gotchas
Free, but Minecraft is needed. Java is required to play and develop mods.
Each mod targets a specific game version.

## What it is not
Neither a mod nor a launcher.
The README points to external documentation for creating mods.

## Alternatives
None named in the README.

## For you
Skip it: video game modding, outside the data, AI and MLOps field.
