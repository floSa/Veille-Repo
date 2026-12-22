---
schema: 1
depot: Balatro-Multiplayer/BalatroMultiplayerPvP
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

# Balatro-Multiplayer/BalatroMultiplayerPvP

> **Mod PvP** de Balatro Multiplayer Platform, doublon apparent du dépôt BalatroMultiplayer.

## Le problème
Affronter d'autres joueurs sur Balatro, un jeu prévu pour le solo.

## Ce que ça fait vraiment
Même README et même description que BalatroMultiplayer, avec les mêmes dossiers.
`core.lua` initialise lib, rulesets et layers.
`pvp_api` relaie les actions entre joueurs avec arbitrage et reconnexion.
Des tests unitaires vérifient la logique.

## Comment c'est branché
```mermaid
flowchart TD
  CR["core.lua"] --> LI["lib/_init.lua"]
  LI --> RS["rulesets/_rulesets.lua"]
  PN["pvp_api/net.lua"] --> AH["networking/action_handlers.lua"]
  AH --> RF["pvp_api/referee.lua"]
  RJ["pvp_api/reconnect.lua"] --> PN
  TU["tests/unit/score_test.lua"] --> LI
```

## Essayer
Aucune commande : installer via r2modman ou dans le dossier `Mods`.

## Coût et pièges
Balatro via Steam, Steamodded, Lovely et MultiplayerAPI requis.
Identité, étoiles et dates identiques à l'autre dépôt : probablement un renommage.

## Ce que ce n'est pas
Pas un projet distinct à suivre en plus du premier.

## Alternatives
- BalatroMultiplayerServer : serveur associé, pas un concurrent.

## Pour toi
Ignorer : mod de jeu, et de surcroît doublon dans le catalogue.

