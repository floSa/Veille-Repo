# wesnoth/wesnoth

> **Turn-based tactical strategy game**, free software, single-player or multiplayer.

## The problem
Tactical games are often closed: you can neither modify them nor add your own campaigns.

## What it actually does
A C++ engine handles the interface, the AI and the map editor.
The content (units, campaigns) is described in WML and Lua under `data`.
Multiplayer online or on the same machine, and play against the AI.
Maps, eras and campaigns created by the community.

## How it is wired
```mermaid
flowchart TD
  CMAKE["CMakeLists.txt"] --> GUI["src gui"]
  SCONS["SConstruct et scons"] --> GUI
  PO["po traductions"] --> GUI
  LUA["src scripting"] --> CORE["data core"]
  CORE --> CAMP["data campaigns"]
  AI["src ai"] --> DAI["data ai"]
```

## Trying it
No command documented in the README: install through Steam, itch.io, Mac App Store, SourceForge or Flatpak; building is described in INSTALL.

## Cost and gotchas
Free, donations accepted. Code under GPL v2+; new art contributions are under CC BY-SA 4.0. The iOS port is no longer maintained, the Android one is in alpha.

## What it is not
It is neither a generic game engine nor a reinforcement learning environment.
The expected contribution is mostly in C++ (C++14 and beyond), art and game testing.

## Alternatives
None named in the README.

## For you
Skip: it is a game to play, with no value for data, AI or MLOps work.
