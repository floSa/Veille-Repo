# pagefaultgames/pokerogue

> **Pokémon fan game** roguelite playable in the browser, developed by a community.

## The problem
Players look for a variant of Pokémon battling with fresh runs and stackable items.

## What it actually does
Chains battles with stackable items, biomes, trainers and bosses.
The battle scene orchestrates phases that rely on the rules data and the interface.
Automated tests with dedicated mocks and matchers.

## How it is wired
```mermaid
flowchart TD
  V["vite.config.ts"] --> B["battle-scene.ts"]
  B --> P["src/phases"]
  P --> D["src/data"]
  B --> U["src/ui"]
  T["test/tests"] --> B
  S["scripts"] --> D
```

## Trying it
No command documented in this README.

## Cost and gotchas
Code under AGPL-3.0, documentation and assets under CC-BY-NC-SA: commercial use forbidden for the latter.
Some assets have no licence information.

## What it is not
Not an official Nintendo product, it is a fan game.
Not a freely reusable base because of the mixed licences.

## Alternatives
not documented in the README.

## For you
Skip: a fan game, with a fragile legal situation and no data interest.
