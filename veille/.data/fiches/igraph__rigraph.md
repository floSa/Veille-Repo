---
schema: 1
depot: igraph/rigraph
source_readme_sha: 9c78a28493c8371c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: adopter
---

# igraph/rigraph

> **Interface R** de la bibliothèque d'analyse de réseaux igraph, pour statisticiens et data scientists.

## Le problème
Calculer centralités, communautés ou chemins sur de grands graphes en R pur est lent et fastidieux.

## Ce que ça fait vraiment
Expose en R les algorithmes d'igraph, dont le code C est compilé dans le paquet.
Une partie des fonctions est générée par les outils stimulus à partir de fichiers yaml.
La documentation comprend une vignette de prise en main en anglais et en espagnol, et des fonctions expérimentales.

## Comment c'est branché
```mermaid
flowchart TD
  G["tools/stimulus"] --> R["R/ fonctions igraph"]
  P["patch cigraph"] --> S["src code C"]
  Cf["configure"] --> S
  S --> R
  T["tests/testthat"] --> R
  V["revdep"] --> R
```

## Essayer
```r
install.packages("igraph")
```

## Coût et pièges
Besoin réel : R. La compilation depuis les sources demande des compilateurs C, C++ et Fortran, plus `glpk` et `libxml2`. Le catalogue ne signale aucune licence : vérifier avant redistribution.

## Ce que ce n'est pas
Pas une base de graphes ni un outil de visualisation dédié. Pas le cœur C d'igraph lui-même, qui vit ailleurs.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Adopter si tu fais de l'analyse de réseaux en R : référence établie, installable directement depuis CRAN.

