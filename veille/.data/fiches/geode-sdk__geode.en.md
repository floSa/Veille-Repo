# geode-sdk/geode

> **Mod loader and modding SDK for the game Geometry Dash.**

## The problem
Loaders that only inject DLLs let mods conflict with each other.

## What it actually does
The loader discovers and manages mods, installs hooks and dispatches events.
A C++ modification API lets you replace game methods.
It brings settings, local storage, a Cocos2d interface and mod downloading.

## How it is wired
```mermaid
flowchart TD
  GD["Geometry Dash"] --> LOAD["load.cpp"]
  LOAD --> REG["Mod.hpp"]
  LOAD --> EV["Dispatch.hpp"]
  API["Modify.hpp"] --> HOOK["VMTHookManager.cpp"]
  HOOK --> REG
  HOOK --> GD
  DL["DownloadManager.cpp"] --> REG
```

## Trying it
No documented command. Installation is described in the online documentation.

## Cost and gotchas
You need to own Geometry Dash and write mods in C++.

## What it is not
Not a mod itself nor a generic tool: everything is tied to Geometry Dash.

## Alternatives
No competing loader is named in the README.

## For you
Skip it, since it is game modding, with no application to AI or MLOps.
