---
schema: 1
depot: cameron314/concurrentqueue
source_readme_sha: 8fa2dea4ad1ae2d7
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: surveiller
---

# cameron314/concurrentqueue

> **File lock-free C++11** à producteurs et consommateurs multiples, en un seul en-tête.

## Le problème
Les files protégées par verrou deviennent un goulot entre threads.
Les alternatives citées (Boost, TBB) imposent des contraintes sur les types.

## Ce que ça fait vraiment
`concurrentqueue.h` fournit une file sûre pour tout nombre de threads, avec opérations groupées.
Elle se compose de sous-files par producteur ; des jetons accélèrent les accès.
Une version bloquante ajoute `wait_dequeue` et des délais via un sémaphore léger.
La mémoire peut être préallouée, et `try_enqueue` n'alloue jamais.

## Comment c'est branché
```mermaid
flowchart TD
  B["blockingconcurrentqueue.h"] --> A["concurrentqueue.h"]
  B --> C["lightweightsemaphore.h"]
  D["c_api"] --> A
  T["tests/unittests"] --> A
  BM["benchmarks.cpp"] --> A
```

## Essayer
```bash
cd build
make benchmarks
bin/benchmarks
vcpkg install concurrentqueue
```

## Coût et pièges
Gratuit ; copier l'en-tête suffit (g++ 4.8 ou VS2012 minimum). La file n'est ni linéarisable ni séquentiellement cohérente.
L'ordre entre producteurs distincts n'est pas garanti, et `try_enqueue` peut échouer sous contention.

## Ce que ce n'est pas
Pas conçue pour les architectures NUMA. Pas un courtier de messages entre processus.

## Alternatives
Aucun dépôt alternatif identifiable ; le README renvoie à sa propre file à un producteur et un consommateur.

## Pour toi
À surveiller si tu écris une extension C++ d'inférence ou d'ingestion multithread ; sinon sans usage direct en Python.

