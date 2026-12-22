---
schema: 1
depot: t0bst4r/home-assistant-matter-hub
source_readme_sha: 282c72920a4b4c0d
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [archivé]
verdict: ignorer
---

# t0bst4r/home-assistant-matter-hub

> **Pont Matter** exposant les entités Home Assistant à Alexa, Apple Home ou Google Home.

## Le problème
Relier Home Assistant aux assistants vocaux passe souvent par le cloud ou une redirection de ports.

## Ce que ça fait vraiment
Simule des ponts Matter en local. Le backend lit les entités, crée un endpoint Matter par entité, et une interface React gère les ponts.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["cli.ts"] --> HA["home-assistant-client.ts"]
  HA --> BR["bridge-service.ts"]
  BR --> EP["entity-endpoint.ts"]
  WA["web-api.ts"] --> BR
  UI["BridgesPage.tsx"] --> WA
```

## Essayer
Aucune commande dans le README : il renvoie à la documentation d'installation.

## Coût et pièges
Nécessite Home Assistant. Projet arrêté depuis janvier 2026 et dépôt archivé : ni correctifs ni support, 171 issues ouvertes.

## Ce que ce n'est pas
Pas un projet à installer aujourd'hui : l'auteur lui-même recommande de passer à un fork.

## Alternatives
- RiDDiX/home-assistant-matter-hub : fork recommandé par l'auteur.

## Pour toi
Ignorer : archivé, et de toute façon hors du champ data et MLOps.

