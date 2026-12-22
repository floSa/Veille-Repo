---
schema: 1
depot: pagefaultgames/pokerogue
source_readme_sha: 4878e2b02bc63c6c
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft, licence à clauses commerciales]
verdict: ignorer
---

# pagefaultgames/pokerogue

> **Fangame Pokémon** roguelite jouable dans le navigateur, développé par une communauté.

## Le problème
Les joueurs cherchent une variante de combat Pokémon à parties renouvelées et objets cumulables.

## Ce que ça fait vraiment
Enchaîne des combats avec objets empilables, biomes, dresseurs et boss.
La scène de combat orchestre des phases qui s'appuient sur les données de règles et l'interface.
Tests automatisés avec mocks et matchers dédiés.

## Comment c'est branché
```mermaid
flowchart TD
  V["vite.config.ts"] --> B["battle-scene.ts"]
  B --> P["src/phases"]
  P --> D["src/data"]
  B --> U["src/ui"]
  T["test/tests"] --> B
  S["scripts"] --> D
```

## Essayer
Aucune commande documentée dans ce README.

## Coût et pièges
Code en AGPL-3.0, documentation et assets en CC-BY-NC-SA : usage commercial interdit pour ces derniers.
Certains assets n'ont aucune information de licence.

## Ce que ce n'est pas
Pas un produit Nintendo officiel, c'est un fangame.
Pas une base réutilisable librement à cause des licences mêlées.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer : jeu de fans, avec une situation juridique fragile et aucun intérêt data.

