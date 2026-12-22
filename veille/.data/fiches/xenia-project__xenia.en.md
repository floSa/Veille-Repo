# xenia-project/xenia

> An **experimental Xbox 360 emulator**, for research and emulation enthusiasts.

## The problem
Xbox 360 games and software only run on the original console.
Studying this platform without an emulator is difficult.

## What it actually does
Emulates the Xbox 360 based on reverse engineering of legally purchased hardware.
The README says: quite a few games run, quite a few do not.
The code lives in src/xenia, built with the xb script and premake5.
Tools help debug the GPU and shaders.

## How it is wired
```mermaid
flowchart TD
  XB["xb, xb.bat, xb.ps1"] --> PM["premake5.lua"]
  PM --> X["src/xenia"]
  TP["third_party"] --> X
  SP["tools/shader-playground"] --> X
  GD["tools/gpu-trace-diff"] --> X
  DC["docs/cpu.md et gpu.md"] --> X
```

## Trying it
No command in the README: it points to the Quickstart page and building.md.

## Cost and gotchas
Free. Uneven compatibility: check the game list before expecting anything.
License not identified by GitHub.

## What it is not
Not a finished product nor a way to play the whole catalogue.
The project explicitly excludes any illegal use.

## Alternatives
None named in the README.

## For you
Skip: a system emulation topic, technically interesting but outside a data and MLOps profile.
