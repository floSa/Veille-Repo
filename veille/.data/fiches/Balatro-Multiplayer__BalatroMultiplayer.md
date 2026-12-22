---
schema: 1
depot: Balatro-Multiplayer/BalatroMultiplayer
source_readme_sha: ee2d9a91544f844c
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Balatro-Multiplayer/BalatroMultiplayer

> **Mod PvP** pour Balatro où des joueurs s'affrontent sur la même graine à chaque boss.

## Le problème
Balatro est un jeu solo ; il n'offre pas de compétition directe entre joueurs.

## Ce que ça fait vraiment
Réunit généralement 2 à 16 joueurs dans un salon jusqu'au dernier en vie.
S'appuie sur MultiplayerAPI pour connexion, comptes, salons et classements.
Des rulesets et layers définissent les règles ; `pvp_api` gère file d'attente et synchronisation.
Le mod historique est figé sur la branche `legacy/main`.

## Comment c'est branché
```mermaid
flowchart TD
  CR["core.lua"] --> LI["lib/_init.lua"]
  LI --> RS["rulesets/_rulesets.lua"]
  RS --> LY["layers/_layers.lua"]
  UP["ui/pvp_main_menu.lua"] --> PQ["pvp_api/queue.lua"]
  PQ --> PF["pvp_api/flow.lua"]
  PF --> AH["networking/action_handlers.lua"]
```

## Essayer
Aucune commande : installer via r2modman ou manuellement dans le dossier `Mods`.

## Coût et pièges
Balatro via Steam, Steamodded, Lovely et MultiplayerAPI requis ; l'ancien mod doit être retiré.
Le lanceur BET proposé est fermé. Une partie du code est écrite avec une IA générative.

## Ce que ce n'est pas
Pas autonome : le serveur et l'API vivent dans d'autres dépôts.

## Alternatives
- BalatroMultiplayerServer : serveur associé, plutôt qu'une alternative.

## Pour toi
Ignorer : mod de jeu vidéo sans valeur pour un travail data ou IA.

