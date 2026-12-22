# Balatro-Multiplayer/BalatroMultiplayer

> **PvP mod** for Balatro where players face off on the same seed at each boss.

## The problem
Balatro is a single-player game; it offers no direct competition between players.

## What it actually does
Generally brings 2 to 16 players together in a lobby until the last one alive.
Relies on MultiplayerAPI for connection, accounts, lobbies and leaderboards.
Rulesets and layers define the rules; `pvp_api` handles the queue and synchronisation.
The historical mod is frozen on the `legacy/main` branch.

## How it is wired
```mermaid
flowchart TD
  CR["core.lua"] --> LI["lib/_init.lua"]
  LI --> RS["rulesets/_rulesets.lua"]
  RS --> LY["layers/_layers.lua"]
  UP["ui/pvp_main_menu.lua"] --> PQ["pvp_api/queue.lua"]
  PQ --> PF["pvp_api/flow.lua"]
  PF --> AH["networking/action_handlers.lua"]
```

## Trying it
No command: install through r2modman or manually into the `Mods` folder.

## Cost and gotchas
Balatro via Steam, Steamodded, Lovely and MultiplayerAPI required; the old mod must be removed.
The offered BET launcher is closed source. Part of the code is written with generative AI.

## What it is not
Not standalone: the server and the API live in other repositories.

## Alternatives
- BalatroMultiplayerServer: the companion server, rather than an alternative.

## For you
Skip: a video game mod of no value for data or AI work.
