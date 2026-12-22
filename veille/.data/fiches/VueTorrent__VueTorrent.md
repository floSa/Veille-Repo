---
schema: 1
depot: VueTorrent/VueTorrent
source_readme_sha: f3e2a739df0aaca1
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# VueTorrent/VueTorrent

> **Une interface web alternative pour qBittorrent**, adaptée au mobile.

## Le problème
L'interface web d'origine de qBittorrent est austère et peu pratique sur téléphone.

## Ce que ça fait vraiment
Remplace l'habillage et s'appuie sur l'API web de qBittorrent : ajout, pause, sélection de fichiers, recherche, graphiques.
S'installe comme application web progressive.
Un backend optionnel, en cours de développement, stocke des réglages côté serveur.

## Comment c'est branché
```mermaid
flowchart TD
  idx["index.html"] --> main["src/main.ts"]
  main --> app["src/App.vue"]
  app --> comp["src/components"]
  comp --> sto["src/stores"]
  sto --> api["API qBittorrent"]
  vite["vite.config.ts"] --> idx
```

## Essayer
```bash
npm install
npm start
docker-compose up -d
```

## Coût et pièges
Gratuit, GPL-3.0 ; demande un qBittorrent. En développement, désactiver la validation d'en-tête Host affaiblit une protection.
L'installation est décrite dans le wiki.

## Ce que ce n'est pas
Ce n'est pas un client torrent autonome.

## Alternatives
Le README ne nomme que l'interface classique de qBittorrent, qui reste compatible.

## Pour toi
À ignorer : habillage d'un client de téléchargement, sans lien avec la data ou l'IA.

