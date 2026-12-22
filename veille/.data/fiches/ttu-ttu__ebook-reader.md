---
schema: 1
depot: ttu-ttu/ebook-reader
source_readme_sha: d0ad17b9b283349c
ecrite_le: 2026-12-22
nature: app
deploiement: SaaS
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# ttu-ttu/ebook-reader

> Liseuse web de livres numériques, pensée pour les apprenants du japonais.

## Le problème
Lire en japonais avec un dictionnaire au survol demande du texte dans le navigateur, avec affichage vertical et suivi de lecture.

## Ce que ça fait vraiment
Elle ouvre EPUB, HTMLZ et texte brut, en lecture continue ou paginée, horizontale ou verticale, compatible avec les extensions de dictionnaire comme Yomitan. Elle gère signets, bibliothèque, statistiques, objectifs et synchronisation GDrive, OneDrive ou locale, hors ligne.

## Comment c'est branché
```mermaid
flowchart TD
  WS["pnpm-workspace.yaml"] --> WEB["apps/web"]
  COMPOSE["docker-compose.yml"] --> DOCK["apps/web/Dockerfile"]
  DOCK --> WEB
  ESL["eslint.config.js"] --> WEB
  PRE[".husky/pre-commit"] --> ESL
  MSG[".husky/commit-msg"] --> LINT[".commitlintrc.yaml"]
```

## Essayer
Aucune commande documentée dans le README ; la liseuse est hébergée sur https://reader.ttsu.app.

## Coût et pièges
Gratuit, BSD-3-Clause. Les données sont stockées dans le navigateur ; supprimer un livre efface son signet.

## Ce que ce n'est pas
Le projet est en maintenance seule, sans réponse rapide à attendre. Les autres langues que le japonais peuvent mal fonctionner.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu lis en japonais : sans rapport avec la donnée.

