---
schema: 1
depot: ethereum-lists/chains
source_readme_sha: d04e2235fdbdd8a9
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# ethereum-lists/chains

> **Registre JSON des réseaux EVM**, pour wallets, explorateurs et développeurs.

## Le problème
Deux réseaux partageant un identifiant ouvrent la porte aux attaques par rejeu.

## Ce que ça fait vraiment
Un fichier par chaîne dans `_data/chains` : RPC, devise, explorateurs, chaîne parente.
Icônes publiées sur IPFS.
Un processeur Gradle valide chaque contribution ; des agrégats JSON sont publiés sur chainid.network.

## Comment c'est branché
```mermaid
flowchart TD
  CH["_data/chains"] --> PR["processor/src"]
  IC["_data/icons"] --> PR
  MO["model/src"] --> PR
  SK["chainSchema.json"] --> SCK["schemaCheck.js"]
  SCK --> CH
```

## Essayer
```bash
./gradlew run
npx prettier --write _data/*/*.json
```

## Coût et pièges
Gratuit, MIT. Certaines URL RPC demandent une clé (Infura).
Les RPC listés sont fournis par des tiers : ne pas leur faire confiance d'office.

## Ce que ce n'est pas
Ce n'est pas un fournisseur de nœuds ni une garantie de légitimité d'un réseau.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : référentiel Web3, utile seulement pour une analyse de données on-chain multi-réseaux.

