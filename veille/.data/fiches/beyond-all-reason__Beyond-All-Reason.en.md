# beyond-all-reason/Beyond-All-Reason

> **Free real-time strategy game** on the Recoil engine, for players and contributors.

## The problem
Large-scale strategy games open to contribution are rare.

## What it actually does
This repository contains the game's Lua code; the Chobby lobby is in another repository.
Development goes through a clone in the `games` folder with a `.sdd` suffix.
Automated Lua tests run with Busted and Lux.

## How it is wired
Simplified diagram based on the one provided.
```mermaid
flowchart TD
  PL["Joueur"] --> LOB["BAR lobby"]
  LOB --> ENG["Recoil engine"]
  ENG --> CODE["BAR game code"]
  TB["Terraform Brush"] --> MAP["map_library.py"]
  MAP --> GH["Dépôt GitHub"]
```

## Trying it
```bash
git clone --recurse-submodules https://github.com/beyond-all-reason/Beyond-All-Reason.git BAR.sdd
busted
lx test
```

## Cost and gotchas
You must first install the full game; Lua 5.1 and Lux for tests.
831 open issues; license to be checked.

## What it is not
Not a game engine: Recoil is separate.
Not playable from this repository alone.

## Alternatives
No alternative named in the README.

## For you
Skip: video game, with no documented data or AI application.
