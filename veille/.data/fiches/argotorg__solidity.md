---
schema: 1
depot: argotorg/solidity
source_readme_sha: 79a3ce9352428ddc
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence copyleft]
verdict: ignorer
---

# argotorg/solidity

> **Compilateur du langage** de smart contracts Solidity, pour développeurs sur Ethereum.

## Le problème
Écrire directement en bytecode EVM est impraticable et risqué.

## Ce que ça fait vraiment
Compile un langage typé vers l'EVM, avec analyse, génération et optimisation Yul.
Propose une ligne de commande `solc` et une version wasm.
Inclut une vérification formelle et une large suite de tests.

## Comment c'est branché
```mermaid
flowchart TD
  S["solc/"] --> CS["CompilerStack"]
  CS --> L["liblangutil/"]
  L --> A["libsolidity/analysis"]
  A --> G["libsolidity/codegen"]
  G --> Y["libyul/"]
  Y --> E["libevmasm/"]
```

## Essayer
Aucune commande documentée : le README renvoie à la documentation et à l'IDE Remix.

## Coût et pièges
Version 0.x avec ruptures régulières ; utiliser la dernière publiée.
Le déploiement de contrats coûte des frais sur le réseau.

## Ce que ce n'est pas
Pas un portefeuille ni un réseau de test.
Compiler sans erreur ne garantit pas la sécurité d'un contrat.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : développement blockchain, hors du profil data, IA et MLOps.

