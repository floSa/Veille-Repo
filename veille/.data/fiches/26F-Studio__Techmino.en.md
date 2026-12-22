# 26F-Studio/Techmino

> A **block game** in Lua bringing together many modern rules, for fans of the genre.

## The problem
Modern block game rules are scattered across several games.

## What it actually does
A game written on LÖVE, with many modes. The code separates the `Zframework/` engine, the modes, their event rules, the screens and the languages. Versions exist for Android, Linux, Windows, macOS and iOS.

## How it is wired
```mermaid
flowchart TD
  MAIN["main.lua"] --> ZF["Zframework/"]
  MAIN --> SCN["parts/scenes/"]
  SCN --> MODES["parts/modes/"]
  MODES --> EVT["parts/eventsets/"]
  SCN --> LANG["parts/language/"]
  ZF --> MED["media/"]
```

## Trying it
No command documented; download the version for your platform.

## Cost and gotchas
Free, donations possible via PayPal. The official site and wiki are under construction.

## What it is not
Not a ready-to-use reinforcement learning environment: no agent interface is announced.

## Alternatives
None cited in the README.

## For you
Skip it: it is a game, with no documented API usable for AI experiments.
