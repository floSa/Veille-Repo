---
schema: 1
depot: NebulousCloud/helix-hl2rp
source_readme_sha: f92d007df931d099
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# NebulousCloud/helix-hl2rp

> **Schéma de jeu de rôle** Half-Life 2 pour le framework Helix, destiné aux administrateurs de serveurs.

## Le problème
Helix fournit le cadre, mais pas l'univers, les factions ni les objets.

## Ce que ça fait vraiment
`sh_schema.lua` déclare factions (citoyens, police, OTA), classes et objets.
Des hooks et entités (serrure combine, champ de force) ajoutent le comportement serveur et client.

## Comment c'est branché
```mermaid
flowchart TD
  INIT["gamemode/init.lua"] --> SCH["schema/sh_schema.lua"]
  SCH --> FAC["schema/factions"]
  SCH --> ITM["schema/items"]
  SCH --> HK["schema/sv_hooks.lua"]
  ENT["entities"] --> HK
  PLG["plugins/writing"] --> SCH
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Demande le framework Helix et un serveur de jeu ; les détails ne sont pas documentés.

## Ce que ce n'est pas
Pas un gamemode autonome.
Dernier push en 2024.

## Alternatives
Non documenté.

## Pour toi
À ignorer : scripts Lua de serveur de jeu, sans rapport avec ton métier.

