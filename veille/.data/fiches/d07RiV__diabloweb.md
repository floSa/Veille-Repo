---
schema: 1
depot: d07RiV/diabloweb
source_readme_sha: ae722e1358a5e8d9
ecrite_le: 2026-12-22
nature: app
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# d07RiV/diabloweb

> **Portage navigateur de Diablo 1 en WebAssembly, pour joueurs nostalgiques.**

## Le problème
Le jeu d'origine vise d'anciens systèmes.
Y rejouer sur téléphone ou dans un navigateur n'est pas possible sans portage.

## Ce que ça fait vraiment
Le code issu de devilution est compilé en WebAssembly et exécuté dans un worker.
Une application React charge les fichiers MPQ, transmet les événements et joue le son.
La version shareware est jouable ; le jeu complet demande son propre DIABDAT.MPQ.

## Comment c'est branché
```mermaid
flowchart TD
  idx["src/index.js"] --> app["src/App.js"]
  app --> ld["api/loader.js"]
  ld --> gw["game.worker.js"]
  gw --> wasm["Diablo.wasm"]
  ld --> fs["src/fs.js"]
  app --> net["webrtc.js / websocket.js"]
```

## Essayer
Aucune commande documentée : la version hébergée est à d07RiV.github.io/diabloweb.

## Coût et pièges
Le jeu complet exige une copie achetée, par exemple chez GoG.
Aucune activité depuis 2022 et aucune licence déclarée.

## Ce que ce n'est pas
Ce n'est pas une distribution du jeu complet.
Ce n'est pas le dépôt des sources WebAssembly, hébergées à part.

## Alternatives
- diasurgical/devilution : le projet de reconstruction dont ce portage dérive.

## Pour toi
À ignorer : démonstration WebAssembly sympathique, mais figée, sans licence et sans lien avec la data.

