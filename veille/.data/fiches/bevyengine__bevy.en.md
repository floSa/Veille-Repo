# bevyengine/bevy

> **A game engine in Rust, organized around entities, components and systems.**

## The problem
Building rendering, input, assets and scheduling for a game is considerable work.

## What it actually does
You configure an application with plugins and systems.
The scheduler runs them on an ECS world, in parallel when possible.
Data is extracted to a 2D and 3D renderer, with UI, text, audio and animation.

## How it is wired
```mermaid
flowchart TD
  APP["app.rs"] --> SCH["schedule.rs"]
  SCH --> SYS["system.rs"]
  SYS --> W["ECS World"]
  AS["Asset Server"] --> W
  W --> EX["bevy_extract"]
  EX --> PC["pipeline_cache.rs"]
```

## Trying it
```bash
git checkout latest
cargo run --example breakout
```

## Cost and gotchas
Free. A very recent Rust version is required, and fast compiles need some configuration.
A release with breaking changes comes out roughly every three months.

## What it is not
Not an engine with a mature editor: the README reports missing features and thin documentation.

## Alternatives
None named in the README.

## For you
Skip: game development in Rust, unrelated to data or MLOps apart from specific simulation.
