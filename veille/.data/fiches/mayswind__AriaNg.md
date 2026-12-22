---
schema: 1
depot: mayswind/AriaNg
source_readme_sha: d08c76161de4c6fe
ecrite_le: 2026-12-22
nature: app
deploiement: rien à installer
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# mayswind/AriaNg

> **Interface web statique pour piloter le téléchargeur aria2.**

## Le problème
aria2 se pilote en ligne de commande ou par RPC, peu pratique pour suivre ses téléchargements.

## Ce que ça fait vraiment
Application AngularJS en HTML et JavaScript : tri, recherche, relance, graphiques de débit, réglages aria2, plusieurs hôtes RPC, via HTTP ou WebSocket.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["src/index.html"] --> RT["router.js"]
  RT --> CT["controllers/list.js"]
  CT --> TK["aria2TaskService.js"]
  TK --> RPC["aria2RpcService.js"]
  RPC --> HT["aria2HttpRpcService.js"]
  RPC --> WS["aria2WebSocketRpcService.js"]
```

## Essayer
```bash
npm install
gulp clean build-bundle
```

## Coût et pièges
Gratuit. Il faut un aria2 en RPC ; la version standard ne s'ouvre pas depuis le système de fichiers, contrairement à la version tout-en-un.

## Ce que ce n'est pas
Pas un téléchargeur : sans aria2, rien ne se passe.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Pratique pour surveiller le téléchargement de gros jeux de données sur un serveur distant.

