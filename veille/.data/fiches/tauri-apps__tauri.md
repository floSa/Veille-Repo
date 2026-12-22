---
schema: 1
depot: tauri-apps/tauri
source_readme_sha: 3aaaf7be9a2f740b
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# tauri-apps/tauri

> **Framework d'applications** de bureau et mobiles avec interface web et cœur Rust.

## Le problème
Les applications web empaquetées avec un navigateur complet sont lourdes à distribuer.

## Ce que ça fait vraiment
L'interface web s'affiche dans la webview du système (WebView2, WKWebView, WebKitGTK) au lieu d'un navigateur embarqué.
Un binaire Rust expose des commandes et des événements au front.
Il fournit empaquetage, mise à jour automatique, icône de barre système et notifications.

## Comment c'est branché
```mermaid
flowchart TD
  web["HTML/CSS/JS"] --> ipc["ipc.js"]
  ipc --> cmd["command.rs"]
  cmd --> runtime["lib.rs"]
  runtime --> plugins["plugin.rs"]
  runtime --> webview["WRY WebView"]
  bundler["tauri-bundler"] --> runtime
```

## Essayer
```bash
npm create tauri-app@latest
```

## Coût et pièges
Gratuit sous Apache-2.0. Des prérequis système, dont la chaîne Rust, sont à installer ; le rendu dépend de la webview de chaque système.

## Ce que ce n'est pas
Pas un cadre d'interface en soi : il faut un front web. Le backend se programme en Rust, pas en Python.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À envisager pour emballer un outil IA local en application légère si Rust ne te rebute pas ; aucun usage data direct.

