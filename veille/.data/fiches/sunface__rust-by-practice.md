---
schema: 1
depot: sunface/rust-by-practice
source_readme_sha: 7b5664e617854417
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: surveiller
---

# sunface/rust-by-practice

> **Livre d'exercices** Rust en anglais et chinois, à corriger jusqu'à compilation.

## Le problème
Lire un tutoriel Rust ne suffit pas pour écrire un vrai projet.

## Ce que ça fait vraiment
Chapitres par thème (ownership, traits, threads, async) avec exemples, exercices et pratiques.
Les exercices se modifient et s'exécutent en ligne, avec solutions.
Difficulté notée de une à quatre étoiles.

## Comment c'est branché
```mermaid
flowchart TD
  SUM["en/src/SUMMARY.md"] --> EN["en/src"]
  EN --> BK["en/book.toml"]
  ZH["zh-CN/src"] --> BK
  EN --> SOL["solutions"]
  EN --> PR["practices"]
  BK --> DEP["en/deploy.sh"]
```

## Essayer
```bash
git clone https://github.com/sunface/rust-by-practice
cargo install mdbook
cd rust-by-practice && mdbook serve en/
```

## Coût et pièges
Gratuit, CC-BY-4.0. Lecture en ligne sur practice.rs ; Cargo seulement pour l'exécution locale.

## Ce que ce n'est pas
Pas un cours théorique complet.
Ne traite pas du Rust appliqué à la data.

## Alternatives
Rust By Example : source d'une partie des exemples, plus orienté démonstration.

## Pour toi
À surveiller : utile si tu veux écrire des extensions Rust pour Python, sinon sans priorité.

