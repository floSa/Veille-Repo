---
schema: 1
depot: base/base
source_readme_sha: 8e254010806b4a6e
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker, service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# base/base

> **Implémentation et nœud** du rollup Ethereum Base, pour les opérateurs et développeurs blockchain.

## Le problème
Exploiter un nœud Base ou tester contre la chaîne demande les composants de dérivation, d'exécution et de soumission de lots.

## Ce que ça fait vraiment
Le nœud lit les données d'Ethereum L1, en dérive l'état L2 et coordonne exécution et séquençage. Le dépôt contient aussi le batcher, la construction de blocs (Flashblocks), les services de preuve et de contestation, et des précompilés natifs. Des devnets locaux sont fournis.

## Comment c'est branché
```mermaid
flowchart TD
  OP["Opérateur"] --> NB["bin/node/src/main.rs"]
  NB --> L1["Ethereum L1"]
  DR["Dérivation L1"] --> EP["Engine processor"]
  SC["Sequencer coordinator"] --> EP
  BT["Batcher service"] --> L1
  PP["proof/driver/src/pipeline.rs"] --> PR["Proof proposer"]
  CH["Dispute challenger"] --> PP
```

## Essayer
```bash
curl -fsSL https://raw.githubusercontent.com/base/base/main/baseup/install | bash
docker compose up --build
NETWORK_ENV=.env.sepolia docker compose up --build
```

## Coût et pièges
Il faut renseigner `BASE_NODE_L1_ETH_RPC` et `BASE_NODE_L1_BEACON`, donc disposer d'un accès L1. Le matériel requis est renvoyé à la documentation.

## Ce que ce n'est pas
Ni un portefeuille ni un SDK d'application. Les promesses de frais et de délais du README concernent le réseau, pas votre nœud.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer pour un profil data ou IA : c'est de l'infrastructure blockchain sans lien avec vos usages.

