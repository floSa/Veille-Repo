---
schema: 1
depot: microsoft/mimalloc
source_readme_sha: 4da8b9090332b52c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# microsoft/mimalloc

> **Allocateur mémoire généraliste remplaçant malloc, pour programmes C, C++ et runtimes.**

## Le problème
L'allocateur système peut fragmenter la mémoire et créer de la contention dans les programmes multithreads.

## Ce que ça fait vraiment
Remplace `malloc` par préchargement ou API `mi_`. Les listes libres sont fragmentées par page et les libérations inter-threads se font par un CAS. Il purge les pages vides, offre des tas distincts et des modes sécurisé ou gardé contre les débordements.

## Comment c'est branché
```mermaid
flowchart TD
  API["mimalloc.h"] --> A["alloc.c"]
  API --> F["free.c"]
  A --> P["page.c"]
  F --> P
  P --> AR["arena.c"]
  AR --> OS["os.c"]
  OS --> PR["prim/prim.c"]
```

## Essayer
```bash
mkdir -p out/release
cd out/release
cmake ../..
make
sudo make install
```

## Coût et pièges
Gratuit. Le mode sécurisé coûte environ 10 % ; les grandes pages OS ne sont ni purgeables ni partageables.

## Ce que ce n'est pas
Pas un profileur de fuites. Les gains annoncés viennent des bancs de l'auteur : à mesurer sur votre charge.

## Alternatives
Le README cite jemalloc et tcmalloc comme points de comparaison, sans lien de dépôt.

## Pour toi
Essai peu coûteux avec `LD_PRELOAD` sur un service d'inférence ou un traitement lourd qui gonfle en mémoire.

