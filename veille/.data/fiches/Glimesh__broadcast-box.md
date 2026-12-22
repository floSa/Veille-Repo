---
schema: 1
depot: Glimesh/broadcast-box
source_readme_sha: 2cdb84c9f4ffd223
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# Glimesh/broadcast-box

> Serveur WebRTC en Go pour diffuser vidéo ou écran avec une latence inférieure à la seconde.

## Le problème
La diffusion classique ajoute plusieurs secondes de délai.

## Ce que ça fait vraiment
Reçoit un flux en WHIP (OBS, FFmpeg, GStreamer, navigateur) et le redistribue en WHEP.
Offre profils à jeton, webhooks d'autorisation, portail admin, statistiques et canaux de données.
Frontend React servi par le serveur.

## Comment c'est branché
```mermaid
flowchart TD
  M["main.go"] --> ENV["internal/environment"]
  M --> S["internal/server"]
  S --> R["internal/webrtc"]
  W["web/src"] --> S
  S --> H["webhook-server"]
  D["docker-compose.yaml"] --> M
```

## Essayer
```bash
export URL=my-server.com
docker-compose up -d
ffmpeg -re -i video-test.mp4 -bf 0 -f whip -authorization ffmpeg-test https://b.siobud.com/api/whip
```

## Coût et pièges
Serveur avec UDP ouvert (`net=host` sur cloud). Par défaut, tout le monde peut diffuser sur une clé non réservée. WHIP exige FFmpeg 8.

## Ce que ce n'est pas
Pas un CDN ni un service d'enregistrement (un exemple externe le fait).

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller pour des démos temps réel ou un flux caméra vers un modèle de vision.

