# forest0xia/dota2bot-OpenHyperAI

> **Lua bot scripts for playing against the computer in Dota 2 custom lobbies.**

## The problem
The built-in bots play in a limited way and do not cover all heroes well.

## What it actually does
Handles 127 heroes: picks, lanes, pushing, defending, item purchases and skills, with chat commands and customization. A FretBots mode gives the bots bonuses. The code is moving to TypeScript compiled to Lua.

## How it is wired
```mermaid
flowchart TD
  HERO["hero_selection.lua"] --> BOT["bot_generic.lua"]
  BOT --> MODE["mode_*_generic.lua"]
  MODE --> FUN["FunLib/jmz_func.lua"]
  BOT --> LIB["BotLib/hero_*.lua"]
  CUS["Customize/general.lua"] --> HERO
  TS["typescript/"] --> FUN
```

## Trying it
No shell command documented: subscribe on the Steam Workshop, create a Local Host lobby and start the game.

## Cost and gotchas
Dota 2 and a Steam account. Each game patch can break heroes.

## What it is not
It is not a learned AI: these are hand-written rules, limited by Valve's API.

## Alternatives
None named as a repository in the README.

## For you
Skip, because there is neither training nor a dataset, only heuristics specific to Dota 2.
