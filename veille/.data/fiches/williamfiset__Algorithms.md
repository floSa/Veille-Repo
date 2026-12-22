---
schema: 1
depot: williamfiset/Algorithms
source_readme_sha: c6e75dd6a683c276
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# williamfiset/Algorithms

> **Implémentations Java** d'algorithmes et de structures de données, avec vidéos, pour apprendre ou réviser.

## Le problème
Comprendre un algorithme à partir d'un pseudo-code seul est difficile ; il faut un code exécutable et clair.

## Ce que ça fait vraiment
Range structures, programmation dynamique, graphes, géométrie, algèbre linéaire, maths, tri et chaînes, avec complexités, tests, diapositives et vidéos pour beaucoup d'entre eux.

## Comment c'est branché
```mermaid
flowchart TD
  M["MODULE.bazel"] --> B["BUILD.bazel"]
  B --> S["src/main"]
  B --> T["src/test"]
  T --> S
  SL["slides/"] --> S
  AG[".claude/SKILL.md"] --> S
```

## Essayer
```bash
bazel run //src/main/java/com/williamfiset/algorithms/search:BinarySearch
bazel test //src/test/...
```

## Coût et pièges
Gratuit sous MIT. JDK 8+ et Bazel (ou le JDK seul) ; Java n'est pas dans la liste des prérequis. Deux calculs de géométrie sont marqués non testés.

## Ce que ce n'est pas
Pas une bibliothèque de production : le but est pédagogique.

## Alternatives
Non documenté.

## Pour toi
À surveiller comme support de révision pour les entretiens, en transposant en Python.

