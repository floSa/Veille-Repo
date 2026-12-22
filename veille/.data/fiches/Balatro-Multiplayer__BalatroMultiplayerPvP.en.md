# Balatro-Multiplayer/BalatroMultiplayerPvP

> **PvP mod** of Balatro Multiplayer Platform, apparent duplicate of the BalatroMultiplayer repository.

## The problem
Facing other players in Balatro, a game designed for single-player.

## What it actually does
Same README and same description as BalatroMultiplayer, with the same folders.
`core.lua` initialises lib, rulesets and layers.
`pvp_api` relays actions between players with refereeing and reconnection.
Unit tests check the logic.

## How it is wired
```mermaid
flowchart TD
  CR["core.lua"] --> LI["lib/_init.lua"]
  LI --> RS["rulesets/_rulesets.lua"]
  PN["pvp_api/net.lua"] --> AH["networking/action_handlers.lua"]
  AH --> RF["pvp_api/referee.lua"]
  RJ["pvp_api/reconnect.lua"] --> PN
  TU["tests/unit/score_test.lua"] --> LI
```

## Trying it
No command: install through r2modman or into the `Mods` folder.

## Cost and gotchas
Balatro via Steam, Steamodded, Lovely and MultiplayerAPI required.
Identity, stars and dates identical to the other repository: probably a rename.

## What it is not
Not a distinct project to follow on top of the first one.

## Alternatives
- BalatroMultiplayerServer: the companion server, not a competitor.

## For you
Skip: a game mod, and a duplicate in the catalogue on top of that.
