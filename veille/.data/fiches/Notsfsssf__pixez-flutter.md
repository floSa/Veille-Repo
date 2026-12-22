---
schema: 1
depot: Notsfsssf/pixez-flutter
source_readme_sha: b8600341e91cda72
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# Notsfsssf/pixez-flutter

> **Client Flutter non officiel pour pixiv, sur mobile et bureau.**

## Le problème
Accéder à pixiv depuis un client tiers, y compris par connexion directe en Chine continentale.

## Ce que ça fait vraiment
Application Dart avec plugins natifs locaux, dont un client HTTP. Une interface spécifique sert le bureau. Distribuée sur Android, iOS et Windows (nightly).

## Comment c'est branché
```mermaid
flowchart TD
  F["lib/fluent"] --> P["lib/page"]
  P --> C["lib/component"]
  P --> M["lib/models"]
  M --> H["plugins/rhttp"]
  P --> D["plugins/pixez_document"]
```

## Essayer
Aucune commande documentée ; téléchargement par les magasins d'applications ou les Releases.

## Coût et pièges
Gratuit. Un compte pixiv est nécessaire en pratique ; la dépendance à un service tiers peut casser l'application.

## Ce que ce n'est pas
Pas une application officielle de pixiv ni un outil de collecte de données.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Usage de loisir, sans intérêt data ou MLOps.

