---
schema: 1
depot: square/leakcanary
source_readme_sha: d2705c4e15364d64
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [matière insuffisante]
verdict: ignorer
---

# square/leakcanary

> **Bibliothèque** Android de détection de fuites mémoire, pour développeurs d'applications.

## Le problème
Les fuites mémoire Android provoquent ralentissements et plantages difficiles à localiser.

## Ce que ça fait vraiment
D'après l'arborescence : `object-watcher` suit les objets détruits.
La famille `shark` analyse le vidage mémoire ; le module Android affiche le résultat.
`plumber` corrige des fuites connues du système.

## Comment c'est branché
```mermaid
flowchart TD
  O["object-watcher"] --> C["android-core"]
  C --> A["shark-android"]
  H["shark-hprof"] --> G["shark-graph"]
  G --> S["shark"]
  S --> A
```

## Essayer
Aucune commande documentée dans le README : il renvoie à square.github.io/leakcanary.

## Coût et pièges
Gratuit, Apache-2.0. Outil pensé pour les builds de développement Android.

## Ce que ce n'est pas
Pas un profileur généraliste ni un outil pour Python ou serveur.
Le README ne détaille rien.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Hors périmètre data et MLOps, sauf application Android avec inférence embarquée.

