# pelican-eggs/eggs

> **Archived collection of JSON templates** to install servers in the Pelican panel.

## The problem
Describing by hand the installation and launch of each game server or service is repetitive.

## What it actually does
Each category folder contains a README and `egg-*.json` files.
The common scripts in `scripts/` handle downloading and extraction.
The repository became read-only from 13 May 2024.
Its content was split into separate repositories by category.

## How it is wired
Simplified diagram based on the code diagram.
```mermaid
flowchart TD
  GE["game_eggs/steamcmd_servers"] --> SCR["scripts/"]
  MC["game_eggs/minecraft"] --> SCR
  BOT["bots/"] --> GEN["generic/"]
  DB["database/"] --> STO["storage/"]
  MON["monitoring/"] --> SOFT["software/"]
  SOFT --> SCR
```

## Trying it
```bash
# Aucune commande documentée dans le README.
```

## Cost and gotchas
Free (MIT), but you need a Pelican panel to use it.
Tickets and contributions must go to the new repositories.

## What it is not
Not the up-to-date source: it is an archive.
Not a server or a panel, only installation descriptions.

## Alternatives
- The per-category repositories (Games, Database, Monitoring, etc.) announced in the README: those are the maintained ones.

## For you
Skip: the repository is archived and targets game hosting, with no value for a data / AI profile.
