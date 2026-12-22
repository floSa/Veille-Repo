---
schema: 1
depot: hyperium/tonic
source_readme_sha: 07c7731c3fdec270
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# hyperium/tonic

> **Implémentation Rust de gRPC** sur HTTP/2, avec génération de code, pour services asynchrones.

## Le problème
Exposer ou consommer un service gRPC en Rust demande un transport HTTP/2 et un générateur de stubs.

## Ce que ça fait vraiment
Client et serveur gRPC asynchrones sur hyper et tokio, avec streaming bidirectionnel.
La génération à partir de fichiers protobuf repose sur prost via `tonic-build`.
TLS par rustls, équilibrage de charge, métadonnées, authentification et contrôle de santé.
Un nouveau cœur `grpc` est en préparation, avec des changements cassants sur la branche principale.

## Comment c'est branché
```mermaid
flowchart TD
  TB["tonic-build"] --> TN["tonic/src"]
  TH["tonic-health"] --> TN
  TR["tonic-reflection"] --> TN
  PG["protoc-gen-grpc-rust"] --> GR["grpc/src"]
  GT["grpc-rustls"] --> GR
  EX["examples"] --> TN
```

## Essayer
Aucune commande documentée dans le README : les tutoriels helloworld et routeguide sont liés.

## Coût et pièges
Gratuit. Rust 1.88 minimum et `protoc` pour certaines API. Pour du code publié, suivre la branche 0.14.x.

## Ce que ce n'est pas
Ni un courtier ni un maillage de services.
La branche principale n'est pas l'API stable.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : pertinent seulement pour un service de modèles écrit en Rust, et l'API est en transition.

