# Revivedx/SavageWindRecomp

> **Static recompilation** of Breath of the Wild into a PC application, from your own copy.

## The problem
The Switch game is capped in resolution and frame rate.
This project runs it natively on Windows, Linux and macOS Apple Silicon.

## What it actually does
Locally recompiles the game's code from your files, version 1.9.0 required.
Adds 30 to 360 frames per second, 4K, upscaling, mods and per-profile saves.
A runtime emulates the console's services and rendering.
Almost all the code is written by an AI, directed and reviewed by a human.

## How it is wired
```mermaid
flowchart TD
  TL["tools"] --> MK["Makefile"]
  MK --> SV["runtime/services"]
  SV --> HLE["runtime/hle"]
  HLE --> NVN["runtime/nvn"]
  FFX["third_party/FidelityFX"] --> NVN
  IM["third_party/imgui"] --> UI["runtime/ui"]
```

## Trying it
No command documented: download the release (zip, AppImage or dmg), launch it and choose the folder of the extracted game.

## Cost and gotchas
Vulkan 1.3 GPU, 8 GB of RAM, about 20 GB of disk, about 15 minutes of recompilation.
No game file provided; the produced builds contain Nintendo code and must not be shared.

## What it is not
It is a beta: bugs, crashes and mechanics broken beyond 30 frames per second.
A fan project not affiliated with Nintendo, with a single validator.

## Alternatives
LAS Recomp: an earlier project cited, built the same way, on another game.

## For you
Skip as a tool; the only interest is a case study of a large project written by a coding agent with human review.
