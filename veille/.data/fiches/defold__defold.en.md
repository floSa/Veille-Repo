# defold/defold

> Complete **game engine** with editor and command-line build tool.

## The problem
Creating a cross-platform game without an engine means handling rendering, objects, packaging and mobile and web targets separately.

## What it actually does
The repository contains the C++ engine (`engine`), the editor (`editor`, in Clojure) and Bob, the tool that builds projects. Targets notably iOS, Android and HTML5. Scripts build the engine from external libraries, which the editor and Bob embed.

## How it is wired
```mermaid
flowchart TD
  EXT["external"] --> ENG["engine/engine"]
  SCR["scripts/build.py"] --> ENG
  DLIB["engine/dlib"] --> GFX["engine/graphics"]
  GFX --> GOBJ["engine/gameobject"]
  GOBJ --> ENG
  EDI["editor/src"] --> BOB["com.dynamo.cr.bob"]
  BOB --> ENG
```

## Trying it
No command documented in the README, which refers to the installation and build guides.

## Cost and gotchas
Free. Building the engine requires installing the whole toolchain. The licence is not recognised by GitHub: read it before any commercial use.

## What it is not
This repository is the engine source, not the entry point to make a game: a game developer downloads the editor. Governance is to be checked, the README says nothing about it.

## Alternatives
None named in the README.

## For you
Off topic for data and AI, unless you have a side game project.
