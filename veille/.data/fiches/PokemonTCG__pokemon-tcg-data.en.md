# PokemonTCG/pokemon-tcg-data

> **Historical JSON data** for Pokémon cards, formerly served by the Pokémon TCG API.

## The problem
Building an application about the cards requires a dataset structured by set.

## What it actually does
One JSON file per set in `cards/en` and `decks/en`, plus the list of sets.
A Ruby script regenerates the old V1 format.
The project is deprecated and the API is due to shut down on 1 March 2027.

## How it is wired
```mermaid
flowchart TD
  SETS["sets/en.json"] --> CARDS["cards/en"]
  SETS --> DECKS["decks/en"]
  CARDS --> RB["v2_to_v1.rb"]
  RB --> V1["cards/en/v1"]
  RD["README.md dépréciation"] --> SETS
```

## Trying it
```bash
git clone https://github.com/PokemonTCG/pokemon-tcg-data.git
gem install json
ruby v2_to_v1.rb
```

## Cost and gotchas
Free to clone, but no license declared: the right to reuse is not established.
Ruby is required only for the V1 format.

## What it is not
It is not a maintained source, nor card prices.
The promoted successor, Scrydex, is a separate service.

## Alternatives
Scrydex, cited by the README as the maintained replacement, is a service and not a repository.

## For you
Skip for anything new, since the project is deprecated and unlicensed, even though it remains an example of JSON data.
