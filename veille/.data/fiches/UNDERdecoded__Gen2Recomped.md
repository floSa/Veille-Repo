---
schema: 1
depot: UNDERdecoded/Gen2Recomped
source_readme_sha: 038d43ff063a9ccc
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# UNDERdecoded/Gen2Recomped

> **Recréation native** en Lua de jeux Pokémon, alimentée par la ROM du joueur.

## Le problème
Jouer à ces anciens jeux passe par un émulateur, qui limite les retouches, les mods et le confort. Le projet réécrit le moteur à la place.

## Ce que ça fait vraiment
Le moteur LÖVE2D importe une ROM, en tire un cache de données, puis exécute cartes, scripts et combats. Il ajoute éditeurs de cartes et de sauvegardes, traduction automatique, sauvegardes cloud et mods. Plusieurs générations sont en alpha ou pré-alpha.

## Comment c'est branché
```mermaid
flowchart TD
  main["main.lua"] --> ui["src/ui"]
  rom["src/import : lecture ROM"] --> cache["data/generated"]
  cache --> world["src/world"]
  script["src/script : VM"] --> world
  mods["mods/"] --> world
  main --> world
```

## Essayer
```bash
scripts/setup.sh --rom "/path/to/Poke Gold.gbc"
scripts/run.sh
```

## Coût et pièges
Il faut LÖVE 11.x, Python 3 et sa propre copie de cartouche. Le projet dépend de marques et de jeux tiers : le risque juridique n'est pas écarté.

## Ce que ce n'est pas
Ce n'est pas un émulateur et aucune ROM n'est fournie. Ce n'est pas lié au site gen1recomp[.]com, que le README déclare non fiable.

## Alternatives
Gen1Recomp : le projet d'origine, limité aux versions Rouge, Bleue et Jaune.

## Pour toi
À ignorer : projet de loisir sur une propriété intellectuelle tierce, sans usage en data ou MLOps.

