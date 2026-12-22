---
schema: 1
depot: jemalloc/jemalloc
source_readme_sha: a40be363759d6047
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# jemalloc/jemalloc

> **Allocateur mémoire** qui limite la fragmentation pour les programmes C et C++ très concurrents.

## Le problème
Un processus long et multi-thread peut voir sa mémoire gonfler par fragmentation et contention avec l'allocateur par défaut.

## Ce que ça fait vraiment
Remplace `malloc` avec des caches par thread et plusieurs arènes.
Rend les pages inutilisées au système par un mécanisme de décroissance, avec un thread de fond.
Offre profilage du tas, statistiques et réglages.
Il sert d'allocateur dans FreeBSD depuis 2005.

## Comment c'est branché
```mermaid
flowchart TD
  api["jemalloc.c"] --> tc["tcache.c"]
  tc --> arena["arena.c"]
  arena --> ext["extent.c"]
  ext --> os["pages.c"]
  bg["background_thread.c"] --> ext
  api --> prof["prof.c"]
```

## Essayer
Aucune commande dans le README : la construction est décrite dans le fichier INSTALL.

## Coût et pièges
Gratuit ; termes dans COPYING. Le gain dépend de la charge et se mesure, il n'est pas acquis.

## Ce que ce n'est pas
Pas un ramasse-miettes ni un détecteur de fuites à part entière.
Ne réduit pas la mémoire que ton code alloue réellement.

## Alternatives
Aucune citée dans le README.

## Pour toi
À connaître pour un service d'inférence ou de traitement dont la mémoire résidente grimpe : on l'essaie par préchargement avant de chercher une fuite ; sinon sans action.

