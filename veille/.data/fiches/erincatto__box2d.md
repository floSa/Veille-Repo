---
schema: 1
depot: erincatto/box2d
source_readme_sha: 49bee2e2c091343e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# erincatto/box2d

> **Moteur de physique 2D en C** pour les jeux, avec déterminisme multiplateforme.

## Le problème
Simuler collisions, contacts et articulations de façon stable demande des années de réglage.

## Ce que ça fait vraiment
L'API `box2d.h` pilote un monde : la broad phase repère les paires proches, les contacts calculent les manifolds, le solveur résout contacts et joints en parallèle avec SIMD.
Enregistrement, rejeu, instantanés et requêtes par lancer de rayon.

## Comment c'est branché
```mermaid
flowchart TD
  API["box2d.h"] --> W["physics_world.c"]
  W --> BP["broad_phase.c"]
  BP --> C["contact.c, manifold.c"]
  C --> S["solver.c"]
  J["joint.c"] --> S
  S --> SCH["scheduler.c, simd.c"]
```

## Essayer
```bash
cmake --preset linux-release
cmake --build --preset linux-release
```

## Coût et pièges
Gratuit, MIT. Compilateur C17 pour la bibliothèque, C++20 pour les exemples.
AVX2 ou Neon utilisés ; repli SSE2 automatique.

## Ce que ce n'est pas
Ce n'est ni un moteur de jeu ni un moteur 3D.
Les exemples graphiques sont une démonstration, pas un framework de rendu.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : le déterminisme et le rejeu en font un bon simulateur pour un projet d'apprentissage par renforcement en 2D.

