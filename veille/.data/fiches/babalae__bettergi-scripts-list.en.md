# babalae/bettergi-scripts-list

> **Community repository of automation scripts for the game Genshin Impact, for BetterGI.**

## The problem
Every player would have to rewrite their gathering routes and combat strategies.

## What it actually does
Gathers collection routes, JavaScript scripts, combat strategies and card decks.
`repo.json` indexes the content.
Naming and review rules frame contributions, and AI-generated combat code is refused.

## How it is wired
```mermaid
flowchart TD
  IDX["repo.json"] --> PA["repo/pathing"]
  IDX --> JS["repo/js"]
  IDX --> CB["repo/combat"]
  IDX --> TC["repo/tcg"]
  API["bettergi.d.ts"] --> JS
  UT["packages/utils"] --> JS
```

## Trying it
No documented command: browse the repository online at bgi.sh.

## Cost and gotchas
Free, but useless without BetterGI and the game. Automating an online game may expose the account to sanctions; the README does not mention it.

## What it is not
It is not the BetterGI software itself. No license is declared.

## Alternatives
No alternative named in the README.

## For you
Skip, since these are game scripts, with no transfer to data or MLOps.
