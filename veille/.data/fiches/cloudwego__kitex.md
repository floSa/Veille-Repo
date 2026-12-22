---
schema: 1
depot: cloudwego/kitex
source_readme_sha: 1f1306177d6b0d81
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# cloudwego/kitex

> **Framework RPC en Go pour microservices, avec Thrift, Protobuf et gRPC.**

## Le problème
Des microservices demandent transport performant, découverte, équilibrage et coupe-circuit, fastidieux à assembler.

## Ce que ça fait vraiment
Fournit client et serveur RPC sur la bibliothèque réseau Netpoll, plusieurs protocoles et modes de flux, la gouvernance de services (retry, limitation, traçage) et un générateur de code.

## Comment c'est branché
```mermaid
flowchart TD
  client["client"] --> lb["pkg/loadbalance"]
  client --> info["pkg/rpcinfo"]
  client --> remote["pkg/remote"]
  server["server"] --> remote
  generic["pkg/generic"] --> remote
  tool["tool/cmd"] --> generic
```

## Essayer
Aucune commande documentée dans le README : voir Getting Started et kitex-examples.

## Coût et pièges
Gratuit, Apache-2.0. Besoin de Go. Les extensions viennent souvent de kitex-contrib. Le mode One-way ne vaut que pour Thrift.

## Ce que ce n'est pas
Pas un framework HTTP ni un service mesh. Les gains annoncés sont à mesurer dans ton contexte.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : une pile ML en Python s'appuiera sur gRPC ou HTTP, pas sur un framework Go.

