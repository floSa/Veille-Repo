---
schema: 1
depot: kowainik/learn4haskell
source_readme_sha: 6722e34abb092134
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# kowainik/learn4haskell

> **Cours** Haskell en quatre chapitres à faire dans son éditeur, pour débutants en programmation fonctionnelle.

## Le problème
Les tutoriels Haskell mêlent peu la théorie et la pratique, et laissent seul face aux concepts comme les monades.
Ici les explications et les exercices sont dans les mêmes fichiers.

## Ce que ça fait vraiment
Quatre fichiers `src/ChapterN.hs` : bases, concepts fonctionnels, types, puis Functor, Applicative et Monad.
Doctests et tests dans `test/` valident les solutions, en local ou par GitHub Actions.
On forke, on résout, on ouvre une PR sur son fork pour demander une relecture.

## Comment c'est branché
```mermaid
flowchart TD
  C1["src/Chapter1.hs"] --> C2["src/Chapter2.hs"]
  C2 --> C3["src/Chapter3.hs"]
  C3 --> C4["src/Chapter4.hs"]
  MK["Makefile"] --> CAB["learn4haskell.cabal"]
  CAB --> C1
  SPEC["test/Spec.hs"] --> T["test/Test/Chapter1.hs"]
  T --> C1
```

## Essayer
```shell
ghcup install ghc 9.12.2
ghcup set ghc 9.12.2
ghcup install cabal 3.14.0.0
make test-chapter1
```

## Coût et pièges
Gratuit, mais il faut installer GHC et Cabal (ou passer par Gitpod, gratuit jusqu'à 50 heures par mois). La relecture par les auteurs n'est pas garantie.

## Ce que ce n'est pas
Pas un cours avancé, ni une bibliothèque. L'habillage Hacktoberfest date de 2020.
Les notions d'écosystème ou de production ne sont pas couvertes.

## Alternatives
Non documenté dans le README.

## Pour toi
À ignorer pour le travail data ou MLOps, Haskell y étant marginal ; à garder seulement si tu veux apprendre la programmation fonctionnelle.

