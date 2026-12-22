---
schema: 1
depot: tokio-rs/prost
source_readme_sha: 0f12f109bff21e8e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# tokio-rs/prost

> **Protocol Buffers pour Rust**, générant des structures annotées depuis des fichiers proto.

## Le problème
Échanger des messages Protobuf en Rust sans code manuel ni types peu idiomatiques.

## Ce que ça fait vraiment
`prost-build` génère le code depuis proto2 et proto3, `prost-derive` implémente les messages, la crate encode et décode ; support `no_std` et annotation de types existants.

## Comment c'est branché
```mermaid
flowchart TD
  CF["config.rs"] --> L["prost-build lib.rs"]
  L --> CG["code_generator.rs"]
  CG --> D["prost-derive lib.rs"]
  D --> M["message.rs"]
  M --> E["encoding.rs"]
  E --> V["varint.rs"]
```

## Essayer
```bash
nix develop
```
Dépendance à déclarer dans `Cargo.toml` : `prost = "0.14"`.

## Coût et pièges
`protoc` doit être installé. Rust 1.85 minimum. Les énumérations sont stockées en `i32`.

## Ce que ce n'est pas
Pas de réflexion ni de descripteurs à l'exécution, et pas un client gRPC.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : utile si tu écris un service d'inférence en Rust avec Protobuf ; rien à faire en Python seul.

