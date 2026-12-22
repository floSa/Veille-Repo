---
schema: 1
depot: vitejs/vite
source_readme_sha: 588718673f32a369
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# vitejs/vite

> **Outil de build** et serveur de développement pour projets web modernes.

## Le problème
Les bundlers classiques démarrent lentement et rechargent mal quand le projet grossit.

## Ce que ça fait vraiment
Un serveur de développement sert les modules ES à la demande avec remplacement à chaud.
La commande de build produit des fichiers statiques avec Rolldown.
Une API de plugins typée étend le tout, et `create-vite` génère des squelettes de projet.

## Comment c'est branché
```mermaid
flowchart TD
  cli["vite.js"] --> config["config.ts"]
  cli --> server["server/index.ts"]
  server --> plugins["pluginContainer.ts"]
  server --> ws["ws.ts"]
  server --> optimizer["optimizer/index.ts"]
  cli --> build["build.ts"]
  build --> plugins
```

## Essayer
Aucune commande documentée dans le README : voir la documentation.

## Coût et pièges
Gratuit sous MIT. Le comportement en développement et en production emprunte deux chemins différents.

## Ce que ce n'est pas
Pas un framework d'interface ni un serveur d'application. Sans front JavaScript, il n'apporte rien.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Le choix par défaut si tu dois écrire un petit front pour exposer un modèle ; sinon hors de ton champ.

