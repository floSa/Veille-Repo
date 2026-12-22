---
schema: 1
depot: axboe/liburing
source_readme_sha: 1bb130b0d32f1c3f
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# axboe/liburing

> Bibliothèque C qui simplifie l'usage d'io_uring, les entrées-sorties asynchrones de Linux.

## Le problème
Utiliser io_uring directement demande de gérer anneaux partagés et appels système bas niveau.

## Ce que ça fait vraiment
Elle crée et détruit les anneaux, prépare les requêtes, les soumet et lit les complétions. Une variante FFI sert les langages sans fonctions `static inline`. Le gros du dépôt est une suite de tests de régression pour la bibliothèque et le noyau.

## Comment c'est branché
```mermaid
flowchart TD
  H["liburing.h"] --> Q["queue.c"]
  H --> S["setup.c"]
  Q --> SY["syscall.c"]
  S --> SY
  SY --> A["arch/x86 et aarch64"]
  T["test"] --> H
```

## Essayer
```bash
./configure --cc=gcc --cxx=g++
make -j$(nproc)
sudo make install
```

## Coût et pièges
Linux seulement, fonctions récentes liées au noyau. La limite `memlock` peut bloquer sur les noyaux 5.11 et antérieurs ; les tests peuvent planter un vieux noyau.

## Ce que ce n'est pas
Ce n'est pas une surcouche de haut niveau ni portable hors Linux.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : couche système que vos frameworks utilisent ou non à votre place, rarement appelée en direct.

