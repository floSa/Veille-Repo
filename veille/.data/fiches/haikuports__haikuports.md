---
schema: 1
depot: haikuports/haikuports
source_readme_sha: 7db0689ed790fd8e
ecrite_le: 2026-12-22
nature: liste
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [matière insuffisante]
verdict: ignorer
---

# haikuports/haikuports

> **Recettes de compilation pour porter des logiciels libres sur le système Haiku.**

## Le problème
Les logiciels libres ne compilent pas tels quels sur Haiku.
Sans recettes partagées, chacun refait les mêmes adaptations.

## Ce que ça fait vraiment
Le dépôt range les paquets par catégories de style Gentoo.
Chaque dossier contient des fichiers `.recipe` qui décrivent source, dépendances et construction.
Le README renvoie au wiki pour tout le reste.

## Comment c'est branché
```mermaid
flowchart TD
  FV["FormatVersions - format des recettes"] --> ML["media-libs"]
  FV --> HA["haiku-apps"]
  DL["dev-libs"] --> LG["dev-lang"]
  LG --> DP["dev-python"]
  DQ["dev-qt"] --> KA["kde-apps"]
  KF["kde-frameworks"] --> KA
```

## Essayer
Aucune commande documentée dans le README ; lire le wiki.

## Coût et pièges
Gratuit, mais utile seulement avec un système Haiku.
La documentation est hors du dépôt.

## Ce que ce n'est pas
Pas le système Haiku lui-même, ni un gestionnaire de paquets pour Linux.
La licence MIT du dépôt ne décrit pas celle des logiciels portés.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : aucun usage data ou IA tant que tu ne développes pas pour Haiku.

