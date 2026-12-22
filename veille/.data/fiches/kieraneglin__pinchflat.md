---
schema: 1
depot: kieraneglin/pinchflat
source_readme_sha: f2c06ecebed213b8
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# kieraneglin/pinchflat

> **Application auto-hébergée** qui télécharge automatiquement chaînes et listes YouTube pour un média-center.

## Le problème
Suivre et archiver des chaînes à la main avec yt-dlp est fastidieux et oublie des vidéos.

## Ce que ça fait vraiment
On définit des règles par chaîne ou liste, l'application vérifie périodiquement et télécharge sur disque.
Nommage configurable, flux RSS pour podcasts, SponsorBlock, notifications Apprise, suppression des anciens fichiers.
Interface web Phoenix avec base SQLite ; aucune lecture intégrée pensée pour la consultation.

## Comment c'est branché
```mermaid
flowchart TD
  web["lib/pinchflat_web"] --> src["pinchflat/sources"]
  src --> fast["fast_indexing"]
  src --> slow["slow_indexing"]
  fast --> dl["downloading"]
  slow --> dl
  dl --> ytdlp["pinchflat/yt_dlp"]
  dl --> notif["lifecycle/notifications"]
```

## Essayer
```bash
docker pull ghcr.io/kieraneglin/pinchflat:latest
docker run \
  -e TZ=America/New_York \
  -p 8945:8945 \
  -v /host/path/to/config:/config \
  -v /host/path/to/downloads:/downloads \
  ghcr.io/kieraneglin/pinchflat:latest
```

## Coût et pièges
Les dossiers montés doivent être inscriptibles. SQLite en mode WAL supporte mal les partages réseau ; changer le mode sur une base existante peut perdre des données.

## Ce que ce n'est pas
Ce n'est pas un lecteur vidéo. L'auteur ne garantit ni stabilité ni compatibilité entre mises à jour.
Dernier push en décembre 2025 pour un outil dépendant de YouTube : à surveiller.

## Alternatives
Tube Archivist : autre archiveur YouTube cité par le README.
ytdl-sub : alternative citée par le README.
TubeSync : alternative citée par le README.

## Pour toi
À ignorer : c'est un outil de loisir média, sans apport pour un travail data ou IA.

