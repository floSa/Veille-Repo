---
schema: 1
depot: grpc/grpc-swift
source_readme_sha: 1e003eab43275b17
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# grpc/grpc-swift

> **Implémentation gRPC 1.x en Swift**, pour maintenir des clients et serveurs existants.

## Le problème
Écrire à la main le transport gRPC et les stubs à partir de fichiers .proto est fastidieux.

## Ce que ça fait vraiment
Génère clients et fournisseurs de services avec protoc-gen-grpc-swift.
Fournit un runtime client à pool de connexions et un serveur HTTP/2.
Version 1 en maintenance : correctifs de bugs et de sécurité uniquement.

## Comment c'est branché
```mermaid
flowchart TD
  PR["Protos echo.proto"] --> PG["protoc-gen-grpc-swift"]
  PG --> CA["ClientCalls"]
  PG --> HD["CallHandlers"]
  CC["ClientConnection.swift"] --> CP["GRPCChannelPool.swift"]
  CP --> CA
  SV["Server.swift"] --> CD["HTTP2ToRawGRPCServerCodec.swift"]
  CD --> HD
```

## Essayer
Aucune commande documentée dans le README ; la documentation est sur Swift Package Index.

## Coût et pièges
Gratuit, Apache-2.0. Le tableau du README marque Swift 6.4 comme non pris en charge.

## Ce que ce n'est pas
Pas la version courante : gRPC Swift 2 vit dans un autre dépôt.
Pas un serveur prêt à déployer.

## Alternatives
grpc/grpc-swift-2 : version majeure actuelle, à choisir pour tout nouveau projet.

## Pour toi
À ignorer : branche en maintenance d'une bibliothèque Swift, à contourner au profit de la version 2.

