---
schema: 1
depot: ubuntu/app-center
source_readme_sha: dbad097639476b2f
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft, matière insuffisante]
verdict: ignorer
---

# ubuntu/app-center

> **Magasin d'applications** d'Ubuntu écrit en Flutter, pour les utilisateurs du bureau.

## Le problème
Les paquets snap et deb ont des sources différentes, ce qui complique la recherche et l'installation.

## Ce que ça fait vraiment
Interface qui unifie snaps et paquets deb via snapd et PackageKit, avec AppStream pour les métadonnées. Un coordinateur gère les opérations d'installation. Un client gRPC récupère les notes.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["main.dart"] --> PG["pages store"]
  PG --> OPS["package_operation_coordinator.dart"]
  OPS --> MAP["package_mapping_resolver.dart"]
  MAP --> SNAP["snapd_service.dart"]
  MAP --> DEB["packagekit_service.dart"]
  PG --> APS["appstream_service.dart"]
  PG --> RAT["app_center_ratings_client"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit. Le README renvoie au guide de contribution et ne décrit ni l'installation ni la compilation.

## Ce que ce n'est pas
Pas un gestionnaire de paquets : il s'appuie sur snapd et PackageKit. Il vise l'écosystème Ubuntu.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : utile au quotidien sur Ubuntu mais sans apport pour un travail data ou IA.

