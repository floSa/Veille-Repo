---
schema: 1
depot: aizhimou/pigeon-pod
source_readme_sha: cead5baff81ab08c
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker, clé d'API]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# aizhimou/pigeon-pod

> **Serveur auto-hébergé** qui transforme chaînes YouTube ou Bilibili en flux RSS de podcasts.

## Le problème
Écouter des vidéos comme des podcasts impose de rester sur la plateforme ou de télécharger à la main.
Les applications de podcast ne lisent que des flux RSS.

## Ce que ça fait vraiment
On abonne des chaînes ou playlists, le serveur télécharge audio ou vidéo avec yt-dlp et publie un flux RSS protégé.
Il offre filtres par mots-clés et durée, rétention, rattrapage d'historique, comptes multiples et alertes d'échec.
Le stockage est local ou compatible S3.

## Comment c'est branché
```mermaid
flowchart TD
  DC["docker-compose.yml"] --> DF["Dockerfile"]
  DF --> BE["backend/src Spring Boot"]
  DF --> FE["frontend/src/App.jsx"]
  FE --> BE
  BE --> DB["SQLite"]
  BE --> YT["yt-dlp"]
```

## Essayer
```bash
docker compose up -d
```
Puis ouvrir `http://localhost:8834`.

## Coût et pièges
Il faut une clé YouTube Data API v3, soumise à quota, et de l'espace disque. Changer le mot de passe par défaut `root` / `Root@123` et ne jamais exposer une instance sans authentification. Sans Docker, Java 17 et yt-dlp sont nécessaires.

## Ce que ce n'est pas
Pas un lecteur de podcasts complet. Changer de mode de stockage ne migre pas les fichiers.
Le téléchargement dépend de yt-dlp et parfois de cookies ou d'un proxy.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller si tu suis des conférences techniques en audio, sans lien direct avec la data ou le MLOps.

