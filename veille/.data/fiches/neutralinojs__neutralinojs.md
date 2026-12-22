---
schema: 1
depot: neutralinojs/neutralinojs
source_readme_sha: 5147d2e53e6e7b97
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# neutralinojs/neutralinojs

> **Cadre d'applications de bureau en HTML et JavaScript sans Chromium embarqué.**

## Le problème
Une petite application Electron embarque Chromium et Node.
Le poids dépasse de loin le besoin.

## Ce que ça fait vraiment
Utilise la webview du système et un serveur statique interne, avec un WebSocket pour les opérations natives.
Cibles : Linux, macOS, Windows, web et Chrome.
Extensible dans n'importe quel langage par IPC d'extensions ou processus enfants.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["main.cpp"] --> SET["settings.cpp"]
  MAIN --> SRV["neuserver.cpp"]
  MAIN --> EXT["extensions_loader.cpp"]
  SRV --> ROUT["router.cpp"]
  SRV --> AUTH["permission.cpp"]
  ROUT --> API["api"]
```

## Essayer
```bash
npm i -g @neutralinojs/neu
neu create hello-world
cd hello-world
neu run
neu build
```

## Coût et pièges
Le rendu varie selon la webview de chaque système.
Vérifier la licence avant de distribuer.

## Ce que ce n'est pas
Pas un remplaçant complet d'Electron : pas de runtime Node intégré.
Pas de cible mobile citée.

## Alternatives
Aucun dépôt nommé ; le README compare avec Electron, NW.js et Tauri.

## Pour toi
À surveiller pour donner une interface légère à un outil Python local, via une extension ou un processus enfant.

