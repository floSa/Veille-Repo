---
schema: 1
depot: SuperTux/supertux
source_readme_sha: 273cc2f062930f9e
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# SuperTux/supertux

> Jeu de plateformes libre inspiré de Super Mario, pour joueurs et contributeurs.

## Le problème
Il manquait un jeu de plateformes classique, libre et disponible sur les systèmes courants.

## Ce que ça fait vraiment
Tux traverse plusieurs mondes, saute sur les ennemis et ramasse des bonus pour sauver Penny.
Le jeu se pilote au clavier ou à la manette, avec des commandes modifiables.
Le moteur C++ charge niveaux, sons et traductions depuis `data`.

## Comment c'est branché
```mermaid
flowchart TD
  main["src/main.cpp"] --> st["src/supertux"]
  st --> obj["src/object"]
  obj --> bad["src/badguy"]
  st --> vid["src/video"]
  lev["data/levels"] --> st
  cm["CMakeLists.txt"] --> main
```

## Essayer
Aucune commande documentée dans le README : télécharger une version stable ou lire `INSTALL.md`.

## Coût et pièges
Gratuit ; sur macOS, l'application n'est pas signée et s'ouvre par le menu contextuel.

## Ce que ce n'est pas
Pas un moteur de jeu générique.
La plupart des données sont sous CC-BY-SA, à distinguer du code GPL.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : c'est un jeu, sans brique utile à un travail data ou MLOps.

