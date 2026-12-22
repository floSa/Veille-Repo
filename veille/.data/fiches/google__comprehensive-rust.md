---
schema: 1
depot: google/comprehensive-rust
source_readme_sha: 357a2253d2d257fc
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# google/comprehensive-rust

> **Cours** Rust de plusieurs jours conçu par l'équipe Android, pour ingénieurs expérimentés.

## Le problème
Former une équipe venant de C++ ou Java à Rust demande un support structuré avec exercices.

## Ce que ça fait vraiment
Couvre la syntaxe, les génériques et la gestion d'erreurs, avec des volets Android, Chromium, embarqué et concurrence.
Le contenu est en Markdown, assemblé par mdbook avec des préprocesseurs maison.
Des traductions sont gérées et les extraits de code sont testés.
Le cours est en ligne, sans rien installer.

## Comment c'est branché
```mermaid
flowchart TD
  S["src"] --> SU["src/SUMMARY.md"]
  SU --> B["book.toml"]
  PO["po"] --> B
  X["xtask"] --> B
  MC["mdbook-course"] --> B
  B --> T["theme"]
```

## Essayer
```bash
git clone https://github.com/google/comprehensive-rust/
cd comprehensive-rust
cargo xtask install-tools
cargo xtask serve
```

## Coût et pièges
Gratuit. Pour générer le site en local, il faut Rust et Bazel (hors liste des prérequis).
Sous Windows, activer les liens symboliques et le mode développeur.

## Ce que ce n'est pas
Pas idéal en autoformation : le cours est pensé pour une salle, avec questions et erreurs de compilation commentées.
Pas une bibliothèque.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À suivre si tu veux écrire des extensions rapides pour Python ou de l'inférence en Rust : support solide et gratuit.

