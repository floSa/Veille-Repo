---
schema: 1
depot: Arknights-yituliu/frontend-v2-plus
source_readme_sha: fea99091c40dbeb5
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# Arknights-yituliu/frontend-v2-plus

> **Front Vue** d'un site chinois de calculateurs pour les joueurs du jeu Arknights.

## Le problème
Optimiser matériaux et bases dans Arknights demande des calculs fastidieux.

## Ce que ça fait vraiment
Propose des pages de recommandation de matériaux, d'enquête sur les opérateurs et d'outils comme un planificateur de tirages.
Les pages Vue s'appuient sur `src/utils` pour les calculs et sur `src/api` pour le serveur.
Le tout est compilé par Vite et servi par `server.js`.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["src/main.js"] --> APP["src/App.vue"]
  APP --> PAGES["src/pages"]
  PAGES --> UTIL["src/utils"]
  PAGES --> API["src/api/BASE_URL.js"]
  VITE["vite.config.js"] --> MAIN
  SRV["server.js"] --> DK["Dockerfile"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Documentation en chinois. La licence n'est pas identifiée. L'ancien domaine a été fermé par la police, selon le README.

## Ce que ce n'est pas
Ce n'est pas le backend ni le jeu.
Le projet refuse le miroir sur Gitcode.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : calculateurs d'un jeu mobile, rien de réutilisable pour la data.

