# praydog/REFramework

> **Modding and scripting framework** for RE Engine games, with VR support.

## The problem
Modifying or extending these games without access to their internal objects requires reverse engineering every time.

## What it actually does
Hooks game methods and exposes typed objects to Lua scripts and plugins (including C#). Includes 6DOF VR, first-person view, free camera, crash and stutter fixes, and an object explorer in developer mode.

## How it is wired
```mermaid
flowchart TD
  author["Auteur de mod"] --> plugin["PluginManager.cpp"]
  author --> lua["Scripts Lua"]
  plugin --> api["API.cpp"]
  plugin --> comp["Compiler.cs"]
  hook["HookManager.cpp"] --> game["Jeu RE Engine"]
  hook --> types["RETypeDB.cpp"]
  sdk["SDK.cpp"] --> types
```

## Trying it
```bash
WINEDLLOVERRIDES="dinput8.dll=n,b" %command%
```
Steam option for Proton; on Windows, copy `dinput8.dll` into the game folder.

## Cost and gotchas
Free, but you must own the game. VR requires SteamVR or OpenXR.

## What it is not
Not an engine or a tool outside RE Engine games. It injects a DLL into the game, to be avoided where the publisher forbids it.

## Alternatives
None named as a substitute in the README.

## For you
Skip it: video game modding, with no data or MLOps use.
