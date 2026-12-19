---
schema: 1
depot: clockworklabs/BitCraftPublic
source_readme_sha: 7707de95b78be126
ecrite_le: 2026-12-19
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence à clauses commerciales]
verdict: ignorer
---

# clockworklabs/BitCraftPublic

> Code complet du MMORPG BitCraft : client Unity, serveur SpacetimeDB en Rust et services.

## Le problème
Étudier comment un MMORPG réel est bâti sur une base de données réactive est difficile sans code source public.

## Ce que ça fait vraiment
Le dépôt contient le client Unity (2022.3.62f2), le serveur en modules SpacetimeDB écrits en Rust (données en tables, logique en reducers) et des services : authentification, relais, carte du monde, comportement des PNJ, bots de test. Il n'est pas relié aux serveurs officiels.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A["Client Unity (Assets/)"] --> B["RelayServer/"]
  B --> C["BitCraftServer/ (SpacetimeDB, Rust)"]
  D["ApiServer/"] --> C
  E["BotClient/"] --> C
  F["MobMonitorClient/"] --> C
```

## Essayer
Aucune commande dans le README : voir DEVELOP.md pour les prérequis et les étapes.

## Coût et pièges
Gratuit, mais le README ne chiffre pas les prérequis machine. Des paquets Unity payants ne sont pas redistribués : le jeu tourne avec des solutions de repli. Il faut Unity 2022.3.62f2.

## Ce que ce n'est pas
Pas un serveur de jeu à exploiter : faire tourner des serveurs concurrents est interdit. Les ressources artistiques, la musique et la propriété intellectuelle ne s'utilisent pas commercialement.

## Alternatives
SpacetimeDB (la base sur laquelle il repose), citée par le README.

## Pour toi
À ignorer : référence de jeu vidéo sans lien direct avec la data ou le MLOps, avec des clauses d'usage commercial restrictives.

