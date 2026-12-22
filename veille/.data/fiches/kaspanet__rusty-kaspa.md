---
schema: 1
depot: kaspanet/rusty-kaspa
source_readme_sha: a2c0d9ef003b7e22
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# kaspanet/rusty-kaspa

> **Nœud complet Kaspa** en Rust, avec bibliothèques, portefeuille en ligne de commande et SDK WASM.

## Le problème
Participer au réseau Kaspa demande un nœud capable de suivre dix blocs par seconde.

## Ce que ça fait vraiment
Le binaire `kaspad` lance un démon qui orchestre les flux P2P et le consensus.
Les données passent par le consensus, `txscript` et la base, puis sont exposées en gRPC et wRPC.
Il remplace le nœud Go et fournit un CLI, un portefeuille et un simulateur, Simpa.

## Comment c'est branché
```mermaid
flowchart TD
  kaspad["kaspad"] --> daemon["daemon/src"]
  daemon --> protocol["protocol/flows et p2p"]
  daemon --> rpc["rpc/grpc et wrpc"]
  protocol --> cons["consensus/src"]
  cons --> db["database/src"]
  rpc --> wallet["wallet/core"]
  cli["cli/src"] --> rpc
```

## Essayer
```bash
git clone https://github.com/kaspanet/rusty-kaspa
cd rusty-kaspa
cargo run --release --bin kaspad -- --utxoindex
cargo run --release --bin kaspad -- --testnet
```

## Coût et pièges
Compilation avec Rust, clang et Protobuf ; les besoins en mémoire et disque ne sont pas documentés dans l'extrait.
La configuration Windows avec LLVM est délicate. Le pont Stratum est en bêta.

## Ce que ce n'est pas
Ce n'est pas un logiciel de minage.
Les builds de développement WASM ne sont pas pour la production.

## Alternatives
Aucune nommée comme dépôt ; le nœud Go est seulement mentionné comme prédécesseur.

## Pour toi
À ignorer, car c'est une infrastructure de blockchain sans lien avec la data ou l'IA.

