---
schema: 1
depot: argotorg/hevm
source_readme_sha: 800fbca83d0c9a59
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# argotorg/hevm

> **Machine virtuelle Ethereum** pour l'exécution symbolique et l'équivalence de contrats, destinée aux développeurs.

## Le problème
Le fuzzing ne teste que des échantillons d'entrées et peut rater des cas limites d'un contrat.
Il faut explorer les chemins de façon exhaustive.

## Ce que ça fait vraiment
Exécute symboliquement du bytecode, vérifie l'équivalence de contrats et lance du code EVM arbitraire.
Joue les suites de tests Forge en mode symbolique.
`SymExec` construit des expressions que `SMT` et `Solvers` soumettent à z3 pour trouver des contre-exemples.
Issu de dapptools, repris par l'équipe de méthodes formelles de l'Ethereum Foundation en 2022.

## Comment c'est branché
```mermaid
flowchart TD
  CL["cli/cli.hs"] --> UT["src/EVM/UnitTest.hs"]
  UT --> SE["src/EVM/SymExec.hs"]
  SE --> EV["src/EVM.hs"]
  SE --> EP["src/EVM/Expr.hs"]
  EP --> SM["src/EVM/SMT.hs"]
  SM --> SV["src/EVM/Solvers.hs"]
  CL --> EQ["src/EVM/Equivalence.hs"]
  EQ --> SM
```

## Essayer
```bash
apt install z3
nix profile install nixpkgs#haskellPackages.hevm
forge clean
forge build --ast
hevm test --prefix test
```

## Coût et pièges
Gratuit. `z3` doit être installé ; les binaires statiques visent Linux x86 et macOS.
Le développement passe par nix et cabal (Haskell).

## Ce que ce n'est pas
Pas un audit de sécurité complet : il vérifie les propriétés que tu écris.
L'exécution symbolique dépend des limites du solveur.

## Alternatives
Aucune nommée comme concurrente dans le README.

## Pour toi
Surveiller : la technique d'exécution symbolique est instructive, mais l'usage est réservé aux contrats Ethereum.

