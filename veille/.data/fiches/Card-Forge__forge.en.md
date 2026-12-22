# Card-Forge/forge

> **Magic: The Gathering rules engine playable against the AI, for players.**

## The problem
Testing decks and formats requires opponents and strict application of the rules.
Paper play alone does not allow it.

## What it actually does
A Java engine applies the rules: cards, players, abilities, triggers.
Adventure and Quest modes, Sealed, Draft, Commander and Cube formats against the AI, online play.
Desktop and Android clients, and an early iOS version.

## How it is wired
```mermaid
flowchart TD
  desktop["Main.java"] --> game["Game.java"]
  mobile["Forge.java"] --> game
  game --> player["Player.java"]
  player --> trigger["Trigger.java"]
  db["CardDb.java"] --> rules["CardRules.java"]
  ai["AiController.java"] --> sim["GameSimulator.java"]
```

## Trying it
No documented command: you download a release or the snapshot APK.

## Cost and gotchas
Java 17 or later on desktop; Android 11 and 6 GB of RAM at minimum.
On iOS you have to build and sign it yourself.

## What it is not
It is not an official Wizards of the Coast product.
It is not a learning environment for agents: nothing is documented to that effect.

## Alternatives
No alternative named in the README.

## For you
Skip it for work: a rules engine this large could interest a game AI experiment, but no interface intended for that is documented.
