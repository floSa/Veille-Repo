---
schema: 1
depot: Hiram-Wong/zyfun
source_readme_sha: 26f95c8168ec9de4
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# Hiram-Wong/zyfun

> **Lecteur multimédia de bureau agrégeant vidéos et chaînes en direct depuis des sources importées.**

## Le problème
Regarder vidéos, IPTV et contenus de disques réseau oblige à jongler entre lecteurs et listes de sources.
Rien ne les centralise.

## Ce que ça fait vraiment
Application Electron pour Windows, macOS et Linux avec plusieurs moteurs de lecture.
Importe des sources en JSON : sites vidéo, listes IPTV, analyseurs d'adresses, disques.
Sauvegarde WebDAV ou iCloud et touche pour masquer la fenêtre.

## Comment c'est branché
```mermaid
flowchart TD
  REN["src/renderer"] --> PRE["src/preload"]
  PRE --> MAIN["src/main"]
  MAIN --> VLC["packages/vlc"]
  MAIN --> CR["packages/crypto"]
  MAIN --> RES["resources"]
  EB["electron-builder.yml"] --> MAIN
```

## Essayer
```bash
./zyfun.AppImage --no-sandbox
```

## Coût et pièges
Aucune source fournie ; la légalité des flux importés est à ta charge.
Le dépannage macOS proposé désactive Gatekeeper (`spctl --master-disable`), à éviter.

## Ce que ce n'est pas
Pas un service de streaming ni un catalogue de contenus.
L'auteur le réserve à l'étude, sans usage commercial, et demande de le désinstaller sous 24 heures.

## Alternatives
Aucune citée dans le README ; ZY-Player est mentionné comme prédécesseur.

## Pour toi
À ignorer : application de loisir sans lien avec la data, avec des sources de provenance incertaine.

