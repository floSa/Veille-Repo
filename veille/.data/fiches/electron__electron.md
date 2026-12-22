---
schema: 1
depot: electron/electron
source_readme_sha: cb788749d3f0d399
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# electron/electron

> **Framework d'applications de bureau** en JavaScript, HTML et CSS, fondé sur Node.js et Chromium.

## Le problème
Écrire une application de bureau native pour chaque système coûte cher quand on maîtrise déjà le web.

## Ce que ça fait vraiment
Un processus principal crée les fenêtres et accède au système ; des processus de rendu affichent l'interface web.
Les deux communiquent par IPC, avec un pont de contexte pour isoler les API.
Des binaires précompilés s'installent par npm ; Visual Studio Code l'utilise.

## Comment c'est branché
```mermaid
flowchart TD
  dev(("App developer")) --> browser["lib/browser/init.ts"]
  browser --> window["BrowserWindow"]
  window --> renderer["lib/renderer/init.ts"]
  renderer --> bridge["context-bridge.ts"]
  ipcm["ipc-main.ts"] <--> ipcr["ipc-renderer.ts"]
  browser --> ipcm
```

## Essayer
```bash
npm install electron --save-dev
```

## Coût et pièges
Gratuit sous MIT. Chaque application embarque Chromium et Node : prévoir des binaires et une mémoire conséquents.

## Ce que ce n'est pas
Pas un générateur d'interface ni un environnement Python. Le README ne traite ni l'empaquetage ni la mise à jour automatique.

## Alternatives
Aucun dépôt alternatif nommé dans le README (electron/fiddle est un outil d'essai du même projet).

## Pour toi
À connaître pour comprendre les applications IA de bureau construites dessus ; tu n'en as besoin que si tu dois livrer un client installable.

