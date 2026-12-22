---
schema: 1
depot: clap-rs/clap
source_readme_sha: 803041260cb12bb1
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [matière insuffisante]
verdict: ignorer
---

# clap-rs/clap

> **Analyseur d'arguments** en ligne de commande pour programmes Rust.

## Le problème
Écrire à la main l'analyse des options, l'aide et les erreurs est répétitif.

## Ce que ça fait vraiment
Définit un analyseur par API builder ou par macro derive.
`clap_lex` découpe les arguments, `clap_builder` les interprète.
Des crates annexes génèrent complétions shell et pages man.

## Comment c'est branché
```mermaid
flowchart TD
  LEX["clap_lex"] --> B["clap_builder"]
  B --> C["clap"]
  D["clap_derive"] --> C
  B --> CO["clap_complete"]
  B --> M["clap_mangen"]
```

## Essayer
```bash
cargo add clap
```

## Coût et pièges
Gratuit, double licence Apache-2.0 ou MIT. Il faut un projet Rust.

## Ce que ce n'est pas
Pas une bibliothèque d'interface interactive.
Inutile hors de Rust.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer tant que tu n'écris pas en Rust ; pour des scripts Python, la bibliothèque standard ou Typer répondent au même besoin.

