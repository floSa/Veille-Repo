---
schema: 1
depot: SanderMertens/flecs
source_readme_sha: 517d810d228bf057
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: surveiller
---

# SanderMertens/flecs

> **Système entité-composant en C99 et C++17 pour jeux et simulations à grande échelle.**

## Le problème
Des hiérarchies d'objets classiques gèrent mal des millions d'entités simulées.
Le code devient rigide et lent en cache.

## Ce que ça fait vraiment
Stocke les entités par archétypes en colonnes, avec requêtes, relations entre entités et hiérarchies.
Ordonnanceur multi-cœur, réflexion avec sérialisation JSON, statistiques et interface web.
Sans dépendance ; compile aussi pour le navigateur.

## Comment c'est branché
```mermaid
flowchart TD
  INC["include/flecs.h"] --> SRC["src"]
  SRC --> Q["src/query"]
  Q --> ST["src/storage"]
  ST --> DS["src/datastructures"]
  SRC --> AD["src/addons"]
  SRC --> DIST["distr/flecs.c"]
```

## Essayer
Aucune commande d'installation documentée dans le README, seulement des exemples C et C++.

## Coût et pièges
Les liaisons C#, Rust, Zig ou Lua sont tenues par la communauté et peuvent être en retard.
Vérifier la licence dans le dépôt.

## Ce que ce n'est pas
Pas un moteur de jeu : ni rendu ni physique dans le cœur.
Pas de liaison Python citée.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller si tu écris une simulation multi-agents en C++ ; sans liaison Python, il s'intègre mal à un flux data.

