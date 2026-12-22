---
schema: 1
depot: alloy-rs/alloy
source_readme_sha: 06cd17e987114590
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# alloy-rs/alloy

> **Bibliothèque Rust** reliant des applications aux blockchains compatibles Ethereum.

## Le problème
Parler à un nœud Ethereum, typer les réponses et signer demande une pile complète.

## Ce que ça fait vraiment
Fournisseurs HTTP, WebSocket et IPC, contrats, types RPC et signataires locaux, matériels ou cloud.
Découpée en nombreuses caisses activables par fonctionnalités.
Réécriture de `ethers-rs`.

## Comment c'est branché
```mermaid
flowchart TD
  PROV["crates/provider"] --> RTE["rpc-types-eth"]
  PROV --> CONS["crates/consensus"]
  RTE --> CONS
  CONS --> EIPS["crates/eips"]
  CARGO["Cargo.toml workspace"] --> PROV
```

## Essayer
```bash
cargo add alloy
cargo add alloy --features full
```

## Coût et pièges
Rust et Cargo nécessaires, ainsi qu'un point d'accès RPC.
`full` n'inclut pas tout : ENS, signataires cloud et liaisons de nœud restent à activer.

## Ce que ce n'est pas
Ce n'est pas un nœud Ethereum ni un portefeuille.
Le `no_std` n'est pas visé pour la plupart des caisses.

## Alternatives
gakonst/ethers-rs : l'ancienne bibliothèque, si tu maintiens du code existant.

## Pour toi
À ignorer, car la blockchain en Rust est hors de ton champ data et MLOps.

