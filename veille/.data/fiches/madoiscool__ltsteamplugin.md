---
schema: 1
depot: madoiscool/ltsteamplugin
source_readme_sha: d0e7cdfd8a12598a
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, matière insuffisante]
verdict: ignorer
---

# madoiscool/ltsteamplugin

> **Plugin pour le client Steam, dont le README ne décrit pas la fonction.**

## Le problème
Non documenté.

## Ce que ça fait vraiment
D'après le code, `plugin.json` déclare un backend Lua et un script web injecté dans l'interface Steam.
Le script appelle le backend et applique des thèmes CSS.
Une réécriture complète est annoncée.

## Comment c'est branché
```mermaid
flowchart TD
  PJ["plugin.json"] --> MA["backend/main.lua"]
  PJ --> LJ["public/luatools.js"]
  LJ --> MA
  MA --> PA["paths.lua"]
  MA --> SU["steam_utils.lua"]
  LJ --> TJ["themes.json"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Injecter du code dans le client Steam peut exposer le compte ; la finalité exacte reste à vérifier avant toute installation.

## Ce que ce n'est pas
Pas un produit Valve.
Pas un projet documenté : le README ne contient qu'un avis aux contributeurs et un lien Discord.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : rien ne dit ce qu'il fait, et il n'a aucun rapport avec la donnée ou l'IA.

