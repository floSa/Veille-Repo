---
schema: 1
depot: IntersectMBO/plutus
source_readme_sha: 47811f8c530b2a96
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# IntersectMBO/plutus

> **Langage de contrats** de Cardano et son compilateur depuis Haskell, pour développeurs blockchain.

## Le problème
Écrire des contrats sur un registre exige un langage au comportement précisément défini et vérifiable.

## Ce que ça fait vraiment
Le dépôt contient l'implémentation, la spécification et la métathéorie mécanisée de Plutus Core.
Plutus Tx compile du Haskell vers Plutus Core via un plugin GHC.
Des suites de conformité, des benchmarks et des preuves Agda vérifient le cœur.

## Comment c'est branché
```mermaid
flowchart TD
  F["plutus-tx-plugin"] --> IR["plutus-ir"]
  F --> TX["plutus-tx"]
  IR --> PC["plutus-core"]
  PC --> UP["untyped-plutus-core"]
  TX --> L["plutus-ledger-api"]
  L --> PC
  AG["plutus-metatheory"] --> UP
  CF["plutus-conformance"] --> PC
```

## Essayer
```bash
nix develop
```

## Coût et pièges
Besoin réel : Haskell et Nix. Les paquets se consomment via CHaP. Courbe d'apprentissage élevée.

## Ce que ce n'est pas
Pas un nœud Cardano ni un guide pour débutant : le README renvoie les utilisateurs vers une documentation séparée.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : blockchain et Haskell, sans recoupement avec la data ou le MLOps, sauf curiosité pour la vérification formelle.

