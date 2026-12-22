---
schema: 1
depot: ethereumbook/ethereumbook
source_readme_sha: 97724b1acac827c2
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée, matière insuffisante]
verdict: ignorer
---

# ethereumbook/ethereumbook

> **Source du livre** Mastering Ethereum, deuxième édition, pour développeurs de contrats intelligents.

## Le problème
Apprendre Ethereum par des articles dispersés donne une vue incomplète.

## Ce que ça fait vraiment
Il contient le texte en Markdown, assemblé avec mdBook : préface, introduction et 17 chapitres.
Une version en ligne et un achat sur Amazon sont proposés.

## Comment c'est branché
```mermaid
flowchart TD
  B["book.toml"] --> S["src/SUMMARY.md"]
  S --> P["preface.md"]
  S --> I["intro.md"]
  I --> C1["chapter_1.md"]
  C1 --> C9["chapter_9.md"]
  C9 --> C17["chapter_17.md"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Lecture en ligne gratuite ; aucune licence déclarée au catalogue, ne pas réutiliser le texte sans vérifier.

## Ce que ce n'est pas
Pas un outil ni une bibliothèque de développement.

## Alternatives
non documenté

## Pour toi
À ignorer : livre sur la blockchain, hors de la data et de l'IA.

