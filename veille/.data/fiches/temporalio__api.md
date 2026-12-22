---
schema: 1
depot: temporalio/api
source_readme_sha: b4706ac0d0a749c6
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [matière insuffisante]
verdict: surveiller
---

# temporalio/api

> **Définitions protobuf** et OpenAPI de l'API publique de Temporal, pour qui génère des clients.

## Le problème
Parler à Temporal sans contrat formel expose à des clients désynchronisés.
Les changements cassants passent inaperçus sans vérification.

## Ce que ça fait vraiment
Contient les fichiers `.proto` des services workflow et opérateur, avec messages et enums.
Le Makefile contrôle la compatibilité avec buf et régénère les descriptions OpenAPI.
Des exceptions temporaires dans `buf.yaml` autorisent les ruptures pour des fonctions non publiées.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> BF["buf.yaml"]
  MK --> OA["openapi/openapiv3.yaml"]
  BF --> WS["workflowservice/v1/service.proto"]
  WS --> WR["request_response.proto"]
  WR --> HI["history/v1/message.proto"]
  WR --> CO["command/v1/message.proto"]
  HI --> CM["common/v1/message.proto"]
```

## Essayer
S'installe comme sous-module git dans un projet. Après modification des fichiers proto :
```bash
make
```

## Coût et pièges
Gratuit, licence MIT. `make` demande aussi Rust, car il installe et lance `nex-gen`.

## Ce que ce n'est pas
Ce n'est pas le serveur Temporal ni un SDK prêt à l'emploi.
Des ruptures d'API peuvent survenir pendant le développement de nouvelles fonctions.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller si tu orchestres des pipelines avec Temporal : le contrat d'API est la référence, mais on passe normalement par un SDK.

