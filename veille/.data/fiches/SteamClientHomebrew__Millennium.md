---
schema: 1
depot: SteamClientHomebrew/Millennium
source_readme_sha: 4836a45424b7ba81
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# SteamClientHomebrew/Millennium

> **Cadre de modification du client Steam** pour ajouter thèmes et extensions, sous Windows et Linux.

## Le problème
Le client Steam ne permet pas nativement de le personnaliser en profondeur.

## Ce que ça fait vraiment
Un noyau C++ charge des backends Lua et un frontend TypeScript.
Éditeur CSS en direct, extensions avec contrôle complet de Steam.
Bloque l'analytique et les rapports de plantage de Steam.

## Comment c'est branché
```mermaid
flowchart TD
  CMK["CMakeLists.txt"] --> MAIN["src/millennium.cc"]
  MAIN --> ENG["src/engine"]
  ENG --> LUA["src/lua_host"]
  ENG --> TS["src/typescript"]
  TS --> LOC["src/locales"]
  CMK --> PKG["packages/arch, nix"]
```

## Essayer
Aucune commande documentée dans le README ; voir le guide d'installation et BUILDING.md.

## Coût et pièges
Gratuit. Les extensions ont un contrôle total sur Steam : n'installer que des sources fiables.

## Ce que ce n'est pas
Pas un produit Valve ; une mise à jour de Steam peut le casser.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Personnalisation de jeu, sans usage métier.

