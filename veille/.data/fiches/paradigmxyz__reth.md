---
schema: 1
depot: paradigmxyz/reth
source_readme_sha: 6a18a2bd15750e9e
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# paradigmxyz/reth

> **Client d'exécution Ethereum** modulaire en Rust, pour opérateurs de nœuds et développeurs.

## Le problème
Dépendre d'un seul client fragilise le réseau, et les usages RPC ou d'indexation réclament des performances.

## Ce que ça fait vraiment
Synchronise la chaîne par étapes, exécute les transactions, maintient le trie d'état et sert le JSON-RPC.
Dialogue avec un client de consensus via l'Engine API.
Stockage MDBX et fichiers statiques ; chaque crate est réutilisable.

## Comment c'est branché
```mermaid
flowchart TD
  B["node/builder"] --> N["net/network"]
  N --> ST["stages"]
  ST --> P["storage/provider"]
  P --> DB["storage/db"]
  B --> R["rpc-builder"]
  R --> P
```

## Essayer
```bash
git clone https://github.com/paradigmxyz/reth
cd reth
cargo nextest run --workspace
```

## Coût et pièges
Gratuit ; Rust 1.95 et, pour tous les tests, Geth. Un nœud exige du matériel conséquent, non chiffré dans le README.

## Ce que ce n'est pas
Pas un client de consensus : il en faut un en plus.
Ses formats internes ne sont pas durcis contre des données malveillantes ; le support du stockage V1 sera retiré.

## Alternatives
non documenté dans le README en dehors d'OP-Reth, parti dans un autre dépôt.

## Pour toi
À ignorer sauf projet d'indexation on-chain : infrastructure blockchain lourde, hors data et IA classiques.

