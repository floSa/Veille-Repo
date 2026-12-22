# vcmi/vcmi

> **Libre engine** recreating Heroes of Might and Magic III, for players and modders.

## The problem
The original game is closed, hard to mod and difficult to run on recent or mobile systems.
This engine recreates it with extended possibilities.

## What it actually does
Reimplements the rules in a library configured by JSON files.
Runs on Windows, macOS, Linux, Android and iOS, with a mod launcher and a map editor.
Several game AIs and Lua scripts.
About three major versions a year.

## How it is wired
```mermaid
flowchart TD
  CLI["client"] --> LIB["lib"]
  LIB --> CFG["config JSON"]
  MODS["Mods"] --> CFG
  AI["AI/Nullkiller2"] --> LIB
  EDT["mapeditor"] --> LIB
  LCH["launcher"] --> MODS
```

## Trying it
No command documented in the README: download the release and follow the installation guide for your platform.

## Cost and gotchas
Free, GPL-2.0. Saves from another major version are generally not compatible.

## What it is not
It is not the complete game: the engine recreates the original, whose data is not described here as supplied.
Daily builds are not guaranteed stable.

## Alternatives
not documented in the README.

## For you
Skip, unless curious about game AI (the AI folder): it is a hobby, not a data tool.
