---
schema: 1
depot: composewell/streamly
source_readme_sha: 29ef38a2804fc4b4
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# composewell/streamly

> **Bibliothèque Haskell** de flux de données, pour les développeurs de ce langage.

## Le problème
Non détaillé : le README fourni se réduit à un renvoi vers `docs/User/Project/README.md`.

## Ce que ça fait vraiment
D'après le code : types de flux de base dans `core/src/`, API publique dans `src/Streamly/`, support GHCJS, tests et mesures de performance.

## Comment c'est branché
```mermaid
flowchart TD
  CP["cabal.project"] --> CAB["streamly.cabal"]
  CAB --> SRC["src/Streamly/"]
  SRC --> CORE["core/src/"]
  CORE --> JS["jsbits/"]
  TEST["test/Streamly/"] --> SRC
  BENCH["benchmark/Streamly/"] --> SRC
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Demande l'écosystème Haskell. La licence n'est pas identifiée par GitHub et doit être lue avant réutilisation.

## Ce que ce n'est pas
Pas un moteur de flux distribué ni un outil pour Python. Ses performances ne sont pas documentées dans la matière fournie.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf si vous écrivez des pipelines en Haskell, ce qui est rare en data et MLOps.

