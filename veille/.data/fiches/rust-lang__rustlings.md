---
schema: 1
depot: rust-lang/rustlings
source_readme_sha: e9e13f42755ff059
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [matière insuffisante]
verdict: surveiller
---

# rust-lang/rustlings

> **Petits exercices en terminal pour apprendre à lire et écrire du Rust.**

## Le problème
Lire un livre sur Rust sans pratiquer laisse les messages du compilateur incompris.

## Ce que ça fait vraiment
L'apprenant choisit un exercice, modifie le fichier, le lance et avance quand il réussit.
Un mode de surveillance relance les exercices et affiche les retours.
Des commandes de développement vérifient les jeux d'exercices.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["main.rs"] --> INIT["init.rs"]
  CLI --> WATCH["watch.rs"]
  WATCH --> RUN["exercise.rs"]
  RUN --> CARGO["Cargo"]
  CLI --> STATE["app_state.rs"]
  CLI --> DEV["dev.rs"]
```

## Essayer
Aucune commande documentée dans le README : il renvoie vers rustlings.rust-lang.org.

## Coût et pièges
Gratuit. La chaîne d'outils Rust (Cargo) est nécessaire.

## Ce que ce n'est pas
Ce n'est pas un cours complet : le README recommande de le suivre en parallèle du livre officiel Rust.
La fiche repose sur un README très court.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : un bon point d'entrée si tu veux écrire des extensions Rust pour accélérer du Python, inutile sinon.

