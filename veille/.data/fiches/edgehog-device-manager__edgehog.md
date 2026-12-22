---
schema: 1
depot: edgehog-device-manager/edgehog
source_readme_sha: f99e9306be6facfa
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# edgehog-device-manager/edgehog

> **Plateforme de gestion de flotte IoT** (mises à jour, conteneurs, fichiers) pour équipes embarquées.

## Le problème
Mettre à jour et surveiller des appareils embarqués un par un ne tient pas à l'échelle.

## Ce que ça fait vraiment
Suit l'état et la télémétrie de la flotte, lance des campagnes de mise à jour OTA.
Déploie des conteneurs Docker à distance, géolocalise et gère des fichiers.
Tout est exposé par une API GraphQL ; la communication passe par Astarte (MQTT).

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  UI["Frontend"] --> API["API GraphQL"]
  API --> EH["Edgehog en Elixir"]
  EH --> PG["PostgreSQL"]
  EH --> S3["Stockage S3"]
  EH --> AST["Astarte"]
  AST --> DEV["Appareils via MQTT"]
```

## Essayer
```bash
git clone --recurse-submodules git@github.com:edgehog-device-manager/edgehog.git
cd edgehog
just provision-tenant
```

## Coût et pièges
Demande une instance Astarte, PostgreSQL 13+, un stockage S3 et Kubernetes en production.
Le développement local exige Elixir, Erlang et la commande `just`.

## Ce que ce n'est pas
Pas un système autonome : sans Astarte, rien ne communique avec les appareils.
Ni un outil de déploiement de modèles en soi.

## Alternatives
Non documenté.

## Pour toi
À surveiller si tu déploies des modèles sur des appareils edge : la gestion de conteneurs et l'OTA y servent directement.

