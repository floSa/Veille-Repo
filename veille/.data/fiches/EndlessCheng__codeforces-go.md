---
schema: 1
depot: EndlessCheng/codeforces-go
source_readme_sha: 5bb0d3a4c09eeea7
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# EndlessCheng/codeforces-go

> **Modèles d'algorithmes en Go et solutions de concours, commentés en chinois.**

## Le problème
En programmation compétitive, réécrire de mémoire arbres, graphes ou combinatoire coûte du temps et des bogues.
Les références sont dispersées.

## Ce que ça fait vraiment
Range des modèles en Go : structures de données, graphes, mathématiques, programmation dynamique, chaînes.
Fournit des listes d'exercices classées, des solutions LeetCode et Codeforces.
Décrit un mode de test avec comparaison à une solution exhaustive.

## Comment c'est branché
```mermaid
flowchart TD
  README["README.md"] --> CP["copypasta"]
  CP --> TPL["template/generator.go"]
  TPL --> MAIN["main"]
  TPL --> LC["leetcode"]
  CP --> ATC["misc/atcoder"]
  CP --> LUO["misc/luogu"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Documentation en chinois.
Code de concours : à relire avant tout usage en production.

## Ce que ce n'est pas
Pas une bibliothèque Go à importer dans un service.
Pas un cours pour débutants.

## Alternatives
Aucune citée comme concurrente ; OI Wiki et CP-Algorithms figurent parmi les ressources.

## Pour toi
À ignorer sauf préparation d'entretiens algorithmiques en Go : sans rapport avec la data au quotidien.

