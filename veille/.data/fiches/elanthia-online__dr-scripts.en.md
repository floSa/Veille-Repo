# elanthia-online/dr-scripts

> **Collection of Lich scripts** automating tasks in the text game DragonRealms.

## The problem
The game's repetitive activities require many manual commands.

## What it actually does
`.lic` scripts read the character's YAML profiles and data tables; specs and a linter check them.

## How it is wired
```mermaid
flowchart TD
  PROF["profiles/base.yaml"] --> SCR["scripts *.lic"]
  DATA["data"] --> SCR
  GEN["profile-gen"] --> PROF
  SPEC["spec"] --> SCR
  VER["bin/verify-syntax"] --> SCR
```

## Trying it
No documented command: follow the wiki's installation guide.

## Cost and gotchas
Requires Lich and the game; the game's rules on automation are not documented here.

## What it is not
It is not a game client or a general-purpose framework.

## Alternatives
No alternative named in the README.

## For you
Skip it: scripts specific to a game, with no reuse in data or AI.
