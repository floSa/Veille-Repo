---
schema: 1
depot: scalameta/mdoc
source_readme_sha: cfcaf674e0d98a93
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [matière insuffisante]
verdict: ignorer
---

# scalameta/mdoc

> **Documentation markdown avec blocs Scala vérifiés par le compilateur, pour développeurs Scala.**

## Le problème
Les exemples de code d'une documentation cessent de compiler sans que personne le remarque.

## Ce que ça fait vraiment
Compile et exécute les blocs Scala d'un document markdown. Disponible en ligne de commande, plugin sbt, avec support Scala.js et serveur LSP. Inspiré de tut.

## Comment c'est branché
```mermaid
flowchart TD
  CL["cli/src"] --> MD["mdoc/src"]
  SB["mdoc-sbt/src"] --> MD
  LS["mdoc-lsp/src"] --> MD
  PA["parser/shared"] --> MD
  MD --> RN["runtime/src"]
  MJ["mdoc-js/src"] --> MD
```

## Essayer
Aucune commande documentée dans le README ; voir https://scalameta.org/mdoc.

## Coût et pièges
Gratuit. JDK 11 ou plus pour la dernière version ; JDK 8 jusqu'à la v2.6.1.

## Ce que ce n'est pas
Ce n'est pas un générateur de site complet. Il ne concerne que Scala.

## Alternatives
Aucune comparaison dans le README, qui cite seulement tut comme source d'inspiration.

## Pour toi
À ignorer sauf si tu documentes du Scala (bibliothèques Spark par exemple) ; là, il évite les exemples périmés.

