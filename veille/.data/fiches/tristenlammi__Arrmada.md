---
schema: 1
depot: tristenlammi/Arrmada
source_readme_sha: f803a28e1469f129
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker, clé d'API]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# tristenlammi/Arrmada

> **Serveur média unifié** remplaçant la pile *arr pour les particuliers qui auto-hébergent.

## Le problème
Gérer films, séries, livres et demandes avec une demi-douzaine d'applications multiplie bases et réglages.

## Ce que ça fait vraiment
Une application Go avec interface web cherche, télécharge, importe et renomme les médias, gère les demandes, les sous-titres et la conversion vidéo, et se relie à Plex ou Jellyfin. qBittorrent est fourni. La version est en v0.x.

## Comment c'est branché
```mermaid
flowchart TD
  web["web/src"] --> api["internal/httpapi"]
  api --> auto["internal/automation"]
  api --> store["internal/store"]
  auto --> conv["internal/convert"]
  auto --> subs["internal/subtitles"]
  docker["docker/entrypoint.sh"] --> api
```

## Essayer
```sh
curl -fsSL https://raw.githubusercontent.com/tristenlammi/Arrmada/main/install.sh | sh
```

## Coût et pièges
Serveur Linux, Docker Compose et clé TMDB gratuite. Le code est surtout écrit par IA et relu sans audit de sécurité humain ; lire le script avant de le passer à `sh`.

## Ce que ce n'est pas
Ce n'est pas un lecteur vidéo ni une source de contenu : indexeurs et abonnement Usenet restent à fournir, et la légalité des téléchargements relève de l'utilisateur.

## Alternatives
Aucun dépôt nommé ; le README cite Radarr, Sonarr et Overseerr comme modèles remplacés.

## Pour toi
À ignorer : loisir auto-hébergé, sans intérêt métier, à part l'idée des règles d'architecture testées.

