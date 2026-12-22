---
schema: 1
depot: DataDog/dd-sdk-flutter
source_readme_sha: 8d80e3d34cc30078
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [clé d'API, service tiers, compte à créer]
cout: payant
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# DataDog/dd-sdk-flutter

> **Monorepo des paquets Flutter** du SDK Datadog pour superviser des applications.

## Le problème
Sans instrumentation, erreurs, lenteurs et parcours d'une application mobile restent invisibles.

## Ce que ça fait vraiment
Fournit le plugin principal et des extensions : suivi HTTP, gRPC et GraphQL, WebView, session replay et feature flags via un provider OpenFeature. Melos orchestre les paquets et des outils génèrent code et releases.

## Comment c'est branché
```mermaid
flowchart TD
  MEL["melos.yaml"] --> CORE["datadog_flutter_plugin"]
  SR["datadog_session_replay"] --> CORE
  FLAGS["datadog_flags_flutter"] --> CORE
  HTTP["datadog_tracking_http_client"] --> CORE
  DIO["datadog_dio"] --> HTTP
  REL["tools/releaser"] --> MEL
```

## Essayer
Aucune commande documentée dans ce README : voir celui du paquet principal.

## Coût et pièges
Les données partent vers Datadog, service payant à configurer avec tes identifiants. L'ancienne API d'évaluation des flags est dépréciée.

## Ce que ce n'est pas
Ce n'est pas un outil de supervision autonome ni un SDK pour serveurs Python.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf application Flutter déjà supervisée par Datadog : aucun apport pour le suivi de modèles.

