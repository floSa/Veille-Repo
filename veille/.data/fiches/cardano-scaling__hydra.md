---
schema: 1
depot: cardano-scaling/hydra
source_readme_sha: 1c99dff3e43084fb
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# cardano-scaling/hydra

> **Solution de seconde couche** pour Cardano, visant des transactions rapides entre participants.

## Le problème
La couche principale d'une blockchain limite débit et latence, avec des frais par transaction.

## Ce que ça fait vraiment
`hydra-node` exécute un protocole Head coordonné, se connecte aux autres noeuds et à la chaîne Cardano.
API WebSocket et HTTP, client terminal d'exemple `hydra-tui`, état persisté localement.
Réseau configuré statiquement, un seul Head par noeud.

## Comment c'est branché
```mermaid
flowchart TD
  TUI["hydra-tui"] --> API["API WebSocket/HTTP"]
  API --> NODE["hydra-node"]
  NODE --> TX["hydra-tx"]
  NODE --> PL["hydra-plutus"]
  NODE --> BL["hydra-cardano-api"]
  BL --> CA["Cardano Node"]
  BL --> OBS["hydra-chain-observer"]
```

## Essayer
```bash
docker pull ghcr.io/cardano-scaling/hydra-node
docker run --rm ghcr.io/cardano-scaling/hydra-node --help
```

## Coût et pièges
Noeud Cardano et portefeuille nécessaires. Utilisation sur mainnet à tes risques avec des fonds réels.
Lire les problèmes connus avant tout usage ; environ 136 tickets ouverts.

## Ce que ce n'est pas
Pas une solution générale pour toute blockchain.
Pas un système terminé : ouverture directe, réseau maillé et plusieurs Heads manquent.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : infrastructure blockchain spécifique à Cardano, hors du périmètre data et MLOps.

