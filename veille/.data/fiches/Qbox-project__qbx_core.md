---
schema: 1
depot: Qbox-project/qbx_core
source_readme_sha: 7361a2c5abfed9ca
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Qbox-project/qbx_core

> **Cœur de framework** pour serveurs de jeu de rôle FiveM, successeur de qb-core.

## Le problème
Un serveur FiveM doit gérer personnages, métiers, gangs, files d'attente et véhicules.

## Ce que ça fait vraiment
Fournit multipersonnage, métiers et gangs multiples, file d'attente et véhicules persistants.
Expose une API par exports et des modules de hooks et de journalisation.
Offre un pont de compatibilité avec les ressources QB.

## Comment c'est branché
```mermaid
flowchart TD
  FX["fxmanifest.lua"] --> SM["server/main.lua"]
  FX --> CM["client/main.lua"]
  SM --> SP["server/player.lua"]
  SP --> ST["storage/players.lua"]
  ST --> DB["qbx_core.sql"]
  BR["bridge/qb"] --> SM
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Dépend d'oxmysql, ox_lib et ox_inventory, plus un serveur FiveM.
Le README déconseille de modifier le cœur hors configuration.

## Ce que ce n'est pas
Pas un serveur clé en main.
Pas utilisable hors FiveM.

## Alternatives
- qb-core : le framework dont celui-ci prend la suite.

## Pour toi
Ignorer : Lua pour serveurs de jeu, hors de ton périmètre.

