---
schema: 1
depot: fpinscala/fpinscala
source_readme_sha: ae0844f67fbdb95b
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [dernier commit ancien]
verdict: ignorer
---

# fpinscala/fpinscala

> **Exercices, indices et corrigés** du livre Functional Programming in Scala, pour ses lecteurs.

## Le problème
Apprendre la programmation fonctionnelle par la lecture seule ne suffit pas.

## Ce que ça fait vraiment
Fournit des squelettes d'exercices par chapitre, des indices, des réponses expliquées et des tests.
Deux branches, pour la première et la deuxième édition.
Couvre état, parallélisme, parsing, monades et flux d'entrées-sorties.

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md"] --> E["exercises/"]
  T["StateSuite.scala"] --> E
  E --> H["answerkey hint.md"]
  H --> A["answerkey answer.md"]
  A --> S["answers/"]
```

## Essayer
```bash
scala-cli compile .
scala-cli console .
scala-cli test .
```

## Coût et pièges
Gratuit, MIT ; le livre est à part. Besoin réel : Scala CLI. Les tests échouent tant que les exercices ne sont pas faits.

## Ce que ce n'est pas
Pas un cours autonome sans le livre.
Dernier push en décembre 2024.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer, sauf si tu veux apprendre Scala pour Spark : le contenu vise la théorie fonctionnelle, pas la data.

