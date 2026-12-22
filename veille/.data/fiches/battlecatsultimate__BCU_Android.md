---
schema: 1
depot: battlecatsultimate/BCU_Android
source_readme_sha: 84bd821a2044b5c3
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée, dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# battlecatsultimate/BCU_Android

> **Version Android** de Battle Cats Ultimate, pour les joueurs de Battle Cats.

## Le problème
Non documenté dans le README.

## Ce que ça fait vraiment
Projet Android à module unique `app`, lecteur Battle Cats Ultimate d'après le code.
Des sous-modules Git apportent des composants externes.

## Comment c'est branché
```mermaid
flowchart TD
  A["settings.gradle"] --> B["app/build.gradle"]
  C["build.gradle"] --> B
  D[".gitmodules"] --> E["app/src"]
  B --> E
  F["proguard-rules.pro"] --> E
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Java et SDK Android requis. Aucune licence, et le contenu du jeu a ses propres droits (non documenté).

## Ce que ce n'est pas
Ce n'est pas le jeu officiel.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car c'est un outil autour d'un jeu, sans documentation et arrêté depuis 2024.

