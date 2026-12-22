---
schema: 1
depot: mainmatter/100-exercises-to-learn-rust
source_readme_sha: 9be1fe303ebef993
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: surveiller
---

# mainmatter/100-exercises-to-learn-rust

> **Cours Rust progressif** en 100 exercices, pour débutants complets dans le langage.

## Le problème
Lire un manuel Rust sans pratiquer ne fixe ni la possession ni les emprunts.

## Ce que ça fait vraiment
Un livre mdBook renvoie à des exercices numérotés, organisés en workspace Cargo.
Couvre des bases jusqu'aux traits, threads et futures.
Le lanceur wr valide les exercices un à un.
Les solutions sont dans la branche solutions.

## Comment c'est branché
```mermaid
flowchart TD
  SUM["book/src/SUMMARY.md"] --> CH["Chapitres 01 à 08"]
  CH --> EX["exercises/"]
  CAR["Cargo.toml workspace"] --> EX
  EX --> HP["helpers/common"]
  WR[".wr.toml"] --> EX
```

## Essayer
```bash
rustup update
```
La suite des instructions est sur rust-exercises.com.

## Coût et pièges
Besoin réel : Rust stable à jour ; un IDE avec rust-analyzer est conseillé.
Aucune licence déclarée : réutilisation du contenu non autorisée par défaut.

## Ce que ce n'est pas
Pas une bibliothèque ni un cours avancé ; le README ne traite pas d'usage data.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller : bon point d'entrée si tu veux écrire des extensions Rust pour des outils Python, sinon non prioritaire.

