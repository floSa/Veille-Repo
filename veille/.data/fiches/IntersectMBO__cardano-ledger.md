---
schema: 1
depot: IntersectMBO/cardano-ledger
source_readme_sha: dca949734be85afa
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# IntersectMBO/cardano-ledger

> **Spécifications formelles et implémentation Haskell du registre de la blockchain Cardano.**

## Le problème
Les règles d'un registre financier doivent être précises, vérifiables et évoluer sans rompre l'historique.

## Ce que ça fait vraiment
Rassemble pour chaque ère, de Byron à Conway, les spécifications, les modèles exécutables et le code Haskell.
Publie les schémas CDDL de sérialisation et les documents LaTeX.
Des bibliothèques partagées portent les types, l'encodage et les règles.
La spécification vérifiée par machine est complète pour Conway, partielle avant.

## Comment c'est branché
Schéma simplifié d'après la fiche.
```mermaid
flowchart TD
  SPEC["eras/*/formal-spec"] --> IMPL["eras/*/impl"]
  IMPL --> CDDL["cddl-files"]
  IMPL --> TEST["test-suite"]
  LIB["libs/cardano-ledger-core"] --> IMPL
  BIN["libs/cardano-ledger-binary"] --> IMPL
  NIX["nix/"] --> IMPL
```

## Essayer
```bash
nix build .#specs
nix develop
cabal test all
```

## Coût et pièges
Besoin réel : Nix et Haskell ; configurer le cache pour éviter des compilations très longues (la RAM est une estimation de ce type de build).
Le README qualifie le logiciel de préversion, sans support habituel.

## Ce que ce n'est pas
Pas un nœud Cardano à exécuter ni un SDK d'application : c'est la couche de règles du registre.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer hors blockchain : la méthode spécification formelle puis tests est instructive mais trop éloignée du MLOps.

