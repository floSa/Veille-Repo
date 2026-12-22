# Bannerlord-Coop-Team/BannerlordCoop

> **Co-op mod** for playing the Mount & Blade II: Bannerlord campaign with several players.

## The problem
The game's campaign is single-player: you cannot build a kingdom or fight with friends in it.

## What it actually does
It shares a persistent campaign between players, each with their own character and troops, with battles and sieges. A dedicated server is included and recommended. It is optimized for eight players.

## How it is wired
```mermaid
flowchart TD
  core["Coop.Core"] --> gi["GameInterface"]
  core --> miss["Missions"]
  core --> deploy["deploy/SubModule.xml"]
  e2e["E2E.Tests"] --> core
  deploy --> work["Workshop/publish.bat"]
```

## Trying it
No command: subscribe on the Steam Workshop, then enable the Coop module in the launcher.

## Cost and gotchas
The game is required, in the supported version 1.4.8, without other mods or the War Sails DLC.

## What it is not
It is not an official game mode, and compatibility with other mods is not guaranteed.

## Alternatives
None named in the README.

## For you
Skip it: a C# game mod, with no application to data or AI.
