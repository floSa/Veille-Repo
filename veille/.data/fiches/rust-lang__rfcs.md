---
schema: 1
depot: rust-lang/rfcs
source_readme_sha: de391941f6451a51
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# rust-lang/rfcs

> **Propositions de conception du langage Rust**, avec le processus qui les fait accepter.

## Le problème
Des changements majeurs sans cadre commun brouillent la direction d'un langage.

## Ce que ça fait vraiment
Archive les RFC en Markdown dans `text/`.
Décrit quand une RFC est requise et comment la soumettre.
Période finale de commentaires de dix jours avant décision de la sous-équipe.
Publie le tout en livre mdBook.

## Comment c'est branché
```mermaid
flowchart TD
  PR["pull request"] --> TXT["text/"]
  TXT --> GEN["generate-book.py"]
  CFG["book.toml"] --> MDB["mdBook"]
  GEN --> MDB
  MDB --> PAGES["GitHub Pages"]
```

## Essayer
Aucune commande documentée : on forke le dépôt, copie `0000-template.md` vers `text/0000-my-feature.md` et ouvre une pull request.

## Coût et pièges
Gratuit. Rédiger une RFC demande un travail préalable de consensus sur Zulip ou le forum.

## Ce que ce n'est pas
Ce n'est pas la documentation du langage.
Une RFC active ne garantit ni implémentation ni version finale identique.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller comme modèle de processus de décision écrit ; sans usage direct hors Rust.

