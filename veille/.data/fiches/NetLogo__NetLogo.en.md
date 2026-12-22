# NetLogo/NetLogo

> Multi-agent **modeling environment** for teachers, students and simulation researchers.

## The problem
Studying emergent phenomena requires simulating many interacting agents.
Writing that engine and its visualization yourself takes a long time.

## What it actually does
It provides a dedicated language, parsed then executed by a Scala and Java engine.
It is used with a graphical interface or without, for automated experiments.
Extensions add, among other things, geographic data, and BehaviorSearch explores parameters.

## How it is wired
```mermaid
flowchart TD
  PC["parser-core"] --> CORE["netlogo-core"]
  CORE --> HL["netlogo-headless"]
  CORE --> GUI["netlogo-gui"]
  EXT["extensions"] --> CORE
  BS["behaviorsearch"] --> HL
  SBT["build.sbt"] --> CORE
```

## Trying it
No command in the README: the compiled version is downloaded from the website, and compilation is described in the wiki.

## Cost and gotchas
Free. Building from source requires a Java and sbt environment, described as improvable.

## What it is not
This repository is aimed at NetLogo developers, not users.
It is not a Python modeling framework nor a tool for LLM agents.

## Alternatives
None mentioned in the README.

## For you
Watch it if you do multi-agent simulation or teaching, otherwise its dedicated language fits poorly into a Python data pipeline.
