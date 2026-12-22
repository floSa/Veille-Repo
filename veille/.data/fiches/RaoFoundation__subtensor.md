---
schema: 1
depot: RaoFoundation/subtensor
source_readme_sha: 2676e7eef46d3ebc
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# RaoFoundation/subtensor

> **Monorepo de la blockchain Bittensor, avec SDK Python, ligne de commande et documentation.**

## Le problème
Un réseau qui rémunère des contributions d'IA a besoin d'une couche de consensus, d'enregistrement et de paiement.

## Ce que ça fait vraiment
Contient la chaîne Substrate (staking, sous-réseaux, émissions), un EVM et des contrats wasm. Le SDK Python et `btcli` sont générés depuis les métadonnées du runtime, comme les références de documentation. La CI applique chaque changement à une copie de l'état réel.

## Comment c'est branché
```mermaid
flowchart TD
  ND["node/src"] --> RT["runtime/src"]
  RT --> PS["pallets/subtensor"]
  RT --> PC["precompiles/src"]
  RT --> SDK["sdk/python"]
  CR["sdk/bittensor-core"] --> SDK
  SDK --> DC["docs/"]
  DC --> WB["website/apps"]
```

## Essayer
```bash
docker run --rm --name local_chain \
  -p 9944:9944 -p 9945:9945 \
  ghcr.io/raofoundation/subtensor-localnet:devnet
```

## Coût et pièges
La chaîne locale est gratuite ; sur le réseau réel, les opérations engagent des jetons TAO. Compiler depuis les sources demande la chaîne d'outils Rust.

## Ce que ce n'est pas
Le calcul d'IA ne se fait pas ici : il a lieu hors chaîne dans les sous-réseaux. Ce n'est pas une plateforme d'inférence.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf projet crypto : le lien avec l'IA est économique, pas technique.

