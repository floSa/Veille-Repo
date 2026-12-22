---
schema: 1
depot: haukuen/venera
source_readme_sha: 89884eb5bb4e56f0
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, matière insuffisante, mainteneur unique]
verdict: ignorer
---

# haukuen/venera

> **Fork personnel** d'un lecteur de bandes dessinées Flutter à sources JavaScript, avec synchro WebDAV.

## Le problème
Retrouver historique et favoris d'un appareil à l'autre demande une synchronisation que l'on contrôle.

## Ce que ça fait vraiment
Charge des sources JavaScript, lit et gère les favoris, synchronise historique, favoris et réglages par WebDAV sur une base SQLite.

## Comment c'est branché
```mermaid
flowchart TD
  MA["lib/main.dart"] --> IN["lib/init.dart"]
  IN --> JS["js_engine.dart"]
  JS --> CS["comic_source.dart"]
  MA --> PG["lib/pages"]
  AD["app/adapters"] --> EN["sync/engine.dart"]
  EN --> WD["webdav_transport.dart"]
```

## Essayer
```bash
scoop bucket add endless https://github.com/haukuen/endless
scoop install venera
brew tap haukuen/tap
brew install --cask venera
```

## Coût et pièges
Gratuit. Ne pas partager le dossier WebDAV avec le projet d'origine : risque de données corrompues.

## Ce que ce n'est pas
Pas un projet stable : usage personnel avec changements radicaux possibles.

## Alternatives
- Le projet d'origine Venera, mentionné sans lien.

## Pour toi
Ignorer : fork à usage personnel d'un lecteur de loisir.

