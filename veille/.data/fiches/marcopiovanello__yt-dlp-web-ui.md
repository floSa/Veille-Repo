---
schema: 1
depot: marcopiovanello/yt-dlp-web-ui
source_readme_sha: 8d9243b2bcc5fe7c
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, archivé, mainteneur unique]
verdict: ignorer
---

# marcopiovanello/yt-dlp-web-ui

> **Interface web auto-hébergée** pour piloter yt-dlp depuis un NAS ou un serveur.

## Le problème
Lancer yt-dlp en ligne de commande sur un serveur distant est peu pratique.
Suivre les lives à venir à la main aussi.

## Ce que ça fait vraiment
Frontend React, serveur Go en RPC et REST, JWT optionnel.
File d'attente à concurrence limitée, abonnements planifiés, surveillance de lives.
Interface OpenAPI sous `/openapi`.

## Comment c'est branché
```mermaid
flowchart TD
  H["Home.tsx"] --> C["rpcClient.ts"]
  C --> R["server/rpc/service.go"]
  R --> Q["message_queue.go"]
  Q --> D["downloaders/generic.go"]
  S["subscription/runner.go"] --> D
  L["livestream/monitor.go"] --> D
```

## Essayer
```bash
docker pull marcobaobao/yt-dlp-webui
docker run -d -p 3033:3033 -v <your dir>:/downloads marcobaobao/yt-dlp-webui
```

## Coût et pièges
L'authentification est désactivée par défaut et le serveur écoute sur toutes les interfaces.
Le dépôt est archivé ; respecter les conditions des sites téléchargés.

## Ce que ce n'est pas
Ce n'est pas un site public de téléchargement.
Plus de correctifs à attendre.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : dépôt archivé, donc fragile dès que les sites changent ; yt-dlp seul suffit pour constituer un jeu de données.

