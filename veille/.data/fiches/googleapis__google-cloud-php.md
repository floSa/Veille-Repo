---
schema: 1
depot: googleapis/google-cloud-php
source_readme_sha: d528308108382724
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: clé d'API à ta charge
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# googleapis/google-cloud-php

> **Bibliothèques PHP** officielles pour appeler les services Google Cloud depuis une application.

## Le problème
Appeler les API Google Cloud à la main impose de gérer authentification et transport.
Chaque service a ses propres formats.

## Ce que ça fait vraiment
Un monorepo publie un paquet composer par service, avec clients générés, exemples et tests.
L'authentification passe par les identifiants `gcloud`, avec cache de jetons personnalisable.
gRPC est pris en option ou exigé selon le client.

## Comment c'est branché
```mermaid
flowchart TD
  LIB["librarian.yaml"] --> SRC["Compute/src"]
  COMP["composer.json"] --> SRC
  RP["release-please-config.json"] --> COMP
  SRC --> SAMP["Compute/samples"]
  SRC --> TST["Compute/tests"]
  AUTH["AUTHENTICATION.md"] --> SRC
```

## Essayer
```bash
composer require google/cloud-storage
composer require google/cloud-bigquery
gcloud init
gcloud auth application-default login
```

## Coût et pièges
Bibliothèques gratuites, services Google Cloud facturés à ton compte. Il faut PHP et composer, et les extensions grpc et protobuf sont recommandées avec gRPC.

## Ce que ce n'est pas
Pas un client pour toutes les API Google.
Les paquets en version 0.x peuvent rompre la compatibilité à tout moment.

## Alternatives
Aucune bibliothèque Google Cloud concurrente citée ; le README renvoie vers Google APIs Client Library for PHP pour les autres API.

## Pour toi
À ignorer pour un profil data ou IA, car les travaux sur ces services se font d'ordinaire en Python, pas en PHP.

