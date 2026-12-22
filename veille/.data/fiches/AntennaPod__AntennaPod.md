---
schema: 1
depot: AntennaPod/AntennaPod
source_readme_sha: 9fc4c0026288eed3
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# AntennaPod/AntennaPod

> **Gestionnaire de podcasts libre pour Android, distribué sur Google Play et F-Droid.**

## Le problème
Suivre des podcasts sans dépendre d'une plateforme fermée demande un lecteur capable de gérer abonnements et téléchargements.

## Ce que ça fait vraiment
Application Android multi-modules : analyse des flux RSS, recherche de podcasts, téléchargements, lecture en service de fond avec diffusion Chromecast, synchronisation gpodder.net ou Nextcloud, import et export OPML.

## Comment c'est branché
```mermaid
flowchart TD
  app["app"] --> ui["ui/common"]
  ui --> bus["event"]
  net["net/download/service"] --> bus
  feed["parser/feed"] --> model["model"]
  model --> db["storage/database"]
  play["playback/service"] --> model
  sync["net/sync/service"] --> db
```

## Essayer
Aucune commande documentée : installation par Google Play ou F-Droid, compilation comme tout projet Android.

## Coût et pièges
Gratuit. GPL-3.0 : toute redistribution dérivée doit rester ouverte.

## Ce que ce n'est pas
Pas un service d'hébergement de podcasts ni une application iOS. Pas une bibliothèque à intégrer.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Bonne application d'usage personnel, mais à ignorer en veille technique : rien à reprendre pour un projet data.

