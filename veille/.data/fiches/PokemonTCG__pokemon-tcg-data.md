---
schema: 1
depot: PokemonTCG/pokemon-tcg-data
source_readme_sha: 0bbcc579db99a3d6
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# PokemonTCG/pokemon-tcg-data

> **Données JSON historiques** des cartes Pokémon, anciennement servies par la Pokémon TCG API.

## Le problème
Construire une application sur les cartes demande un jeu de données structuré par extension.

## Ce que ça fait vraiment
Un JSON par extension dans `cards/en` et `decks/en`, plus la liste des extensions.
Un script Ruby régénère l'ancien format V1.
Le projet est déprécié et l'API doit fermer le 1er mars 2027.

## Comment c'est branché
```mermaid
flowchart TD
  SETS["sets/en.json"] --> CARDS["cards/en"]
  SETS --> DECKS["decks/en"]
  CARDS --> RB["v2_to_v1.rb"]
  RB --> V1["cards/en/v1"]
  RD["README.md dépréciation"] --> SETS
```

## Essayer
```bash
git clone https://github.com/PokemonTCG/pokemon-tcg-data.git
gem install json
ruby v2_to_v1.rb
```

## Coût et pièges
Clonage gratuit, mais aucune licence déclarée : le droit de réutilisation n'est pas établi.
Ruby est requis seulement pour le format V1.

## Ce que ce n'est pas
Ce n'est pas une source tenue à jour, ni des prix de cartes.
Le successeur mis en avant, Scrydex, est un service distinct.

## Alternatives
Scrydex, citée par le README comme remplacement maintenu, est un service et non un dépôt.

## Pour toi
À ignorer pour du neuf, car le projet est déprécié et sans licence, même s'il reste un exemple de données JSON.

