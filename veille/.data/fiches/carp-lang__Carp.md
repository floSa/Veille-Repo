---
schema: 1
depot: carp-lang/Carp
source_readme_sha: 290456fb0dbf759d
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: []
verdict: ignorer
---

# carp-lang/Carp

> **Langage Lisp** typé statiquement, sans ramasse-miettes, compilé vers C pour jeux et audio.

## Le problème
Les Lisp dynamiques ou à ramasse-miettes conviennent mal au temps réel.
Le C offre la performance mais peu de confort interactif.

## Ce que ça fait vraiment
Gère la mémoire de façon déterministe par suivi de propriété, avec types inférés.
Offre macros Lisp, scripting à la compilation et un REPL.
Le compilateur, en Haskell, émet du C et s'interface facilement avec du code C existant.

## Comment c'est branché
```mermaid
flowchart TD
  R["src/Repl.hs"] --> P["src/Parsing.hs"]
  P --> X["src/Expand.hs"]
  X --> E["src/Eval.hs"]
  E --> I["src/Infer.hs"]
  I --> M["src/Memory.hs"]
  M --> C["src/Emit.hs"]
  C --> H["core/core.h"]
```

## Essayer
Aucune commande documentée dans le README ; voir le manuel du compilateur.

## Coût et pièges
Gratuit, Apache-2.0. Le compilateur est écrit en Haskell et la sortie passe par un compilateur C.

## Ce que ce n'est pas
Projet de recherche : les auteurs déconseillent tout usage important.
La documentation peut être dépassée sans avertissement.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer en production, par avertissement explicite des auteurs ; intéressant seulement par curiosité sur la conception de langages.

