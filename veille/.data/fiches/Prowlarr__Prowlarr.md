---
schema: 1
depot: Prowlarr/Prowlarr
source_readme_sha: 2aed4c890c8a58d2
ecrite_le: 2026-12-22
nature: service
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Prowlarr/Prowlarr

> **Gestionnaire d'indexeurs torrent et Usenet pour les applications de médiathèque de la famille arr.**

## Le problème
Configurer les mêmes indexeurs dans chaque application de médiathèque est répétitif.

## Ce que ça fait vraiment
Centralise indexeurs Usenet et trackers torrent, avec définitions YML personnalisées.
Synchronise la configuration vers Sonarr, Radarr, Lidarr, Readarr et Mylar3.
Suit historique, statistiques et santé, et pousse vers les clients de téléchargement.

## Comment c'est branché
```mermaid
flowchart TD
  UI["React SPA"] --> API["API ASP.NET Core"]
  API --> CORE["NzbDrone.Core"]
  CORE --> DB[("SQLite ou Postgres")]
  CORE --> IDX["Indexeurs externes"]
  CORE --> PVR["Applications PVR"]
  CORE --> HUB["SignalR Hub"]
  HUB --> UI
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Logiciel gratuit sous GPL-3.0 ; les indexeurs et le service Usenet peuvent être payants ou sur compte.

## Ce que ce n'est pas
Pas un client de téléchargement ni une source de contenus.
La légalité de ce qu'on télécharge reste à la charge de l'utilisateur.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : outil de médiathèque domestique, sans apport data ou MLOps.

