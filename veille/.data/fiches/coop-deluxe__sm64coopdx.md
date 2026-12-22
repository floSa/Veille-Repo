---
schema: 1
depot: coop-deluxe/sm64coopdx
source_readme_sha: 6cfb9e982762f80e
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# coop-deluxe/sm64coopdx

> **Multijoueur en ligne pour le portage PC** de Super Mario 64, moddable en Lua.

## Le problème
Les mods multijoueurs précédents ne synchronisaient pas ennemis et événements : les joueurs ne partageaient pas vraiment le même monde.

## Ce que ça fait vraiment
Synchronise entités et niveaux entre joueurs. Exécute des mods Lua, avec une API documentée et générée automatiquement. Poursuit le projet sm64ex-coop.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> PC["src/pc"]
  PC --> G["src/game"]
  G --> E["src/engine"]
  PC --> MODS["mods/"]
  AUTO["autogen/"] --> DOCS["docs/lua"]
  AUTO --> MODS
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. Il faut compiler depuis les sources d'après l'architecture. Aucune licence déclarée, et le jeu d'origine appartient à son éditeur : risque juridique sur la redistribution.

## Ce que ce n'est pas
Pas un jeu officiel ni un projet libre. Le README ne documente ni l'installation ni les fichiers du jeu requis.

## Alternatives
- sm64ex-coop : projet d'origine de djoslin0 que celui-ci prolonge.

## Pour toi
Ignorer : un mod de jeu au statut juridique incertain, sans usage en data ou MLOps.

