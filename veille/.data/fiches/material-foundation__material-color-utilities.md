---
schema: 1
depot: material-foundation/material-color-utilities
source_readme_sha: 8ddfebb9a61d1724
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# material-foundation/material-color-utilities

> Algorithmes de couleur Material 3 en plusieurs langages, pour designers et développeurs.

## Le problème
Choisir à la main des palettes accessibles et cohérentes pour toute une interface est long.

## Ce que ça fait vraiment
Implémente l'espace HCT, les contrastes, les palettes tonales et les schémas dynamiques.
Extrait des couleurs d'une image par quantification puis les classe.
Versions C++, Dart, Java, Swift, TypeScript, Kotlin.

## Comment c'est branché
```mermaid
flowchart TD
  CAM["cpp/cam"] --> PAL["cpp/palettes"]
  Q["quantize"] --> SCH["scheme"]
  PAL --> SCH
  SCH --> DYN["dynamiccolor"]
  HCT["typescript/hct"] --> TSS["typescript/scheme"]
```

## Essayer
Aucune commande documentée ; paquets sur npm et pub.dev.

## Coût et pièges
Gratuit, Apache-2.0. La disponibilité varie selon le langage.

## Ce que ce n'est pas
Pas une bibliothèque de composants d'interface.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller pour des palettes accessibles de tableaux de bord ; sinon marginal.

