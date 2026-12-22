# magefree/mage

> A Magic: The Gathering engine with rules enforcement, against players or AI.

## The problem
Playing Magic online while enforcing complex rules without a referee is difficult.

## What it actually does
Java client and server: over 32,000 cards, games of up to 10 players, drafts and tournaments, AI, deck editor.
Rules and hidden information are enforced server-side.
Around 9,000 unit tests claimed.

## How it is wired
```mermaid
flowchart TD
  CLI["Mage.Client"] --> COM["Mage.Common"]
  SRV["Mage.Server"] --> COM
  SRV --> PLG["Mage.Server.Plugins"]
  PLG --> AI["Mage.Player.AI"]
  SETS["Mage.Sets"] --> MG["Mage (règles)"]
  TST["Mage.Tests"] --> SETS
```

## Trying it
No documented command: download from https://xmage.today/ and follow the instructions.

## Cost and gotchas
Java 8 or later. To play against the AI, also start the local server; increase memory (`-Xmx3000m`) if it stutters.

## What it is not
Not an official product of the game's publisher (not claimed by the README).
Not a ready-to-use game AI research library.

## Alternatives
None named in the README.

## For you
Skip it: a game, interesting only if you are looking for a complex rules environment to experiment with agents.
