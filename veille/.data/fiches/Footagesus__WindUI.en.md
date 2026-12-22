# Footagesus/WindUI

> **Luau interface library for Roblox scripts.**

## The problem
Building menus, buttons and pickers in a Roblox script is repetitive.

## What it actually does
Provides components and elements (buttons, colour picker, notifications, key system) with icons. It is loaded remotely with `loadstring`. The author says it is in beta.

## How it is wired
```mermaid
flowchart TD
  ML["main.lua"] --> IN["src/Init.lua"]
  EX["main_example.lua"] --> IN
  IN --> CP["components"]
  IN --> EL["elements"]
  CP --> MD["modules/Creator.lua"]
  EL --> MD
  MD --> UT["utils"]
```

## Trying it
```bash
# ligne Luau à exécuter dans Roblox, pas dans un shell
loadstring(game:HttpGet('https://raw.githubusercontent.com/Footagesus/WindUI/refs/heads/main/main_example.lua'))()
```

## Cost and gotchas
Loading remote code without a pinned version runs whatever the main branch contains at that moment.

## What it is not
It is not a web interface framework despite its name. Bugs and instability announced; a rewrite is being considered.

## Alternatives
None cited in the README.

## For you
Skip: interface for game scripts, no data or AI use.
