# mouredev/roadmap-retos-programacion

> **Programming exercise path in Spanish, with community solutions in any language.**

## The problem
Learning a language without a progression or answer keys leads to giving up.
Isolated exercises do not build logic.

## What it actually does
Arranges numbered problem statements in `Roadmap`, from syntax to advanced topics.
Anyone can submit their solution by pull request, classified by language.
A script computes the ranking of languages and participants.

## How it is wired
```mermaid
flowchart TD
  README["README.md"] --> R00["00 SINTAXIS"]
  R00 --> R01["01 OPERADORES"]
  R01 --> R02["02 FUNCIONES"]
  R02 --> SOL["ejercicio.md et solutions"]
  SOL --> STATS["stats.py et stats.json"]
```

## Trying it
```bash
git clone [TU-REPOSITORIO]
git checkout -b [EL-NOMBRE-DE-TU-RAMA]
```

## Cost and gotchas
Free; paid courses on mouredev pro are highlighted.
A pull request that does not follow the format is rejected, and without a response within two weeks it is closed.

## What it is not
Neither a complete course nor an automatic judge.
The community solutions are not all reviewed.

## Alternatives
None cited in the README.

## For you
Ignore for an experienced profile: basic exercises, only useful for getting started with a new language.
