# Alex-Rachel/TEngine

> A Unity client framework, documented in Chinese, with hot updating and asset management.

## The problem
Assembling assets, configuration, UI and hotfixes for a Unity game takes time.

## What it actually does
Brings together HybridCLR (hot updating), YooAsset (assets, LRU/ARC caches) and Luban (configuration tables).
Adds events, pools, generated UI and a procedure-based startup chain.
Provides an AI-assisted workflow with verification via `workflow.py`.

## How it is wired
```mermaid
flowchart TD
  LB["Tools/Luban"] --> GC["Configs/GameConfig"]
  GC --> PK["Packages"]
  GE["GameEventSourceGenerator"] --> PK
  PK --> PS["ProjectSettings"]
  PS --> BC["BuildCLI"]
  AG["AGENTS.md"] --> CX[".codex/"]
```

## Trying it
```bash
git clone https://github.com/ALEXTANGXIAO/TEngine.git
git checkout demo
python .codex/scripts/workflow.py doctor
```

## Cost and gotchas
Unity 2021.3.20f1c1 recommended (2019.4 to 2022.3 supported). Documentation in Chinese.

## What it is not
Not a server framework: client only, the .NET servers are merely suggested.

## Alternatives
- JEngine: a hot update solution for Unity.
- DGame: a variant built from TEngine.

## For you
Skip it: Unity game development, outside the data and MLOps scope.
