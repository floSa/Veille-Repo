---
schema: 1
depot: puncsky/system-design-and-architecture
source_readme_sha: 7c724ccf9abd932a
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: surveiller
---

# puncsky/system-design-and-architecture

> **Guide illustré de conception de systèmes**, pour ingénieurs préparant entretiens ou architectures.

## Le problème
Les savoirs sur les grands systèmes sont dispersés et difficiles à relier à une méthode.

## Ce que ça fait vraiment
Études de cas en quatre étapes (besoins, schéma, composants, limites) et fiches de théorie.
Ajouts récents sur les agents et la pile d'inférence LLM.
Anglais et chinois.

## Comment c'est branché
```mermaid
flowchart TD
  RD["README.md"] --> SU["SUMMARY.md"]
  SU --> EN["en/"]
  SU --> ZH["zh-CN/"]
  MK["Makefile"] --> CB["scripts/check-book.py"]
  CB --> EN
  CB --> ZH
```

## Essayer
Aucune commande documentée ; lecture directe.

## Coût et pièges
Gratuit à lire. Aucune licence déclarée : pas de réutilisation des textes. La 2e édition est en cours.

## Ce que ce n'est pas
Pas un cours complet : la conception d'API métier et l'objet sont hors champ.

## Alternatives
Aucune nommée comme alternative.

## Pour toi
À parcourir pour les chapitres inférence LLM, agents, recommandation et fraude, utiles à un ingénieur ML.

