---
schema: 1
depot: tarwin/tinyjsapp
source_readme_sha: 90d84c1a5658fc8f
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# tarwin/tinyjsapp

> **Créateur d'applications de bureau** légères, avec backend JavaScript txiki.js et webview native.

## Le problème
Electron embarque un navigateur entier et produit des applications lourdes pour de petits outils.

## Ce que ça fait vraiment
Il génère un projet avec backend JavaScript (accès système, SQLite) et frontend HTML, reliés par un socket Unix sans serveur HTTP.
Le livrable annoncé pèse environ 6 Mo, avec menus, barre système, notifications et mise à jour automatique.
Des gabarits Vite (React, Vue, Svelte) et un skill pour agents de code sont fournis.

## Comment c'est branché
```mermaid
flowchart TD
  cli["cli.js"] --> tpl["template/src/backend/main.js"]
  fe["frontend/index.html"] --> bridge["runtime/bridge.js"]
  bridge --> tiny["runtime/tiny.js"]
  tpl --> tiny
  tiny --> lin["launcher-linux.cc"]
  tiny --> mac["launcher-macos.cc"]
  tiny --> win["launcher-win.cc"]
```

## Essayer
```bash
curl -fsSL https://tinyjs.app/install | sh
tinyjs new myapp
cd myapp
tinyjs dev
```

## Coût et pièges
Linux demande WebKitGTK 4.1, Windows le runtime WebView2. L'audio AAC et Web Audio posent problème sur Linux.
Projet de juillet 2026 ; l'installation exécute un script téléchargé.

## Ce que ce n'est pas
Ce n'est ni Node ni Chromium : le rendu dépend du webview système, donc varie d'une plateforme à l'autre.

## Alternatives
- Electron : pour un rendu identique partout, au prix du poids.

## Pour toi
À tester pour donner une interface de bureau à un petit outil data local, tant que sa jeunesse ne te gêne pas.

