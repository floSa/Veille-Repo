# satisfactorymodding/SatisfactoryModManager

> **Mod manager for the game Satisfactory, with one-click installation.**

## The problem
Installing mods and their dependencies by hand causes errors and version conflicts.

## What it actually does
Installs mods and their dependencies, reports updates and manages shareable profiles.
A Wails application: Go backend and Svelte interface, which queries the mods API over GraphQL.

## How it is wired
```mermaid
flowchart TD
  MN["main.go"] --> FC["backend/ficsitcli"]
  MN --> AU["backend/autoupdate"]
  FC --> INF["installfinders"]
  FS["frontend/src"] --> MN
  GQ[".graphqlrc.yml"] --> FS
  FC --> UT["backend/utils"]
```

## Trying it
```bash
wails dev
wails build
```

## Cost and gotchas
You must own Satisfactory.
Building requires Go, pnpm, Node and Wails at the versions pinned by CI.

## What it is not
Not a mod manager for other games.

## Alternatives
None named in the README.

## For you
Skip: a player's tool; at best an example of a Wails application.
