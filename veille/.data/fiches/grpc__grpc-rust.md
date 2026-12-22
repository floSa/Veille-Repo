---
schema: 1
depot: grpc/grpc-rust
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

# grpc/grpc-rust

> **Dépôt officiel gRPC pour Rust**, qui héberge tonic et un nouveau cœur en préparation.

## Le problème
Parler gRPC depuis Rust exige client, serveur, TLS et génération de code cohérents entre eux.

## Ce que ça fait vraiment
`tonic` fournit client et serveur HTTP/2 avec streaming, TLS rustls et équilibrage de charge.
`tonic-build` génère le code depuis les fichiers proto ; des crates ajoutent santé, réflexion et types.
Une nouvelle implémentation `grpc`, avec xDS, se construit à côté.
Ce README est identique à celui de la fiche hyperium/tonic : même projet sous un autre chemin.

## Comment c'est branché
```mermaid
flowchart TD
  TB["tonic-build"] --> TN["tonic/src"]
  PG["protoc-gen-grpc-rust"] --> GR["grpc/src"]
  GP["grpc-protobuf"] --> GR
  XD["tonic-xds et xds-client"] --> GR
  TW["tonic-web"] --> TN
  IN["interop"] --> TN
```

## Essayer
Aucune commande documentée dans le README ; les exemples sont dans le dossier `examples`.

## Coût et pièges
Gratuit. Rust 1.88 minimum, `protoc` requis pour certaines API, changements cassants sur la branche principale.

## Ce que ce n'est pas
Pas un second projet distinct de tonic.
Le nouveau cœur n'est pas présenté comme terminé.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller sous ce nom, qui est l'adresse vers laquelle pointent les liens du projet, si tu sers des modèles en Rust.

