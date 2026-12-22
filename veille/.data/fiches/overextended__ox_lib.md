---
schema: 1
depot: overextended/ox_lib
source_readme_sha: 61258b0e75a4b86d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft, matière insuffisante]
verdict: ignorer
---

# overextended/ox_lib

> **Bibliothèque de développement** FiveM avec utilitaires Lua et composants d'interface web.

## Le problème
Chaque ressource FiveM réécrit menus, notifications, barres de progression et utilitaires communs.

## Ce que ça fait vraiment
Des modules Lua client, serveur et partagés couvrent rappels, zones, chargement d'assets et commandes. Une interface React affiche menus, dialogues et notifications. Un paquet npm expose les mêmes fonctions en TypeScript.

## Comment c'est branché
```mermaid
flowchart TD
  manifest["fxmanifest.lua"] --> init["init.lua"]
  init --> res["resource/init.lua"]
  res --> imports["imports/"]
  res --> bridge["interface/client/main.lua"]
  bridge --> web["web/src/App.tsx"]
  ts["package/common"] --> web
```

## Essayer
Aucune commande documentée dans le README : une archive de release et un paquet npm `@overextended/ox_lib` sont proposés.

## Coût et pièges
Il faut un serveur FiveM. Licence LGPL-3.0 et accord de contribution à signer pour participer.

## Ce que ce n'est pas
Ce n'est pas un framework de jeu de rôle complet, et cela ne sert pas hors FiveM.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : outillage de serveur de jeu, sans usage data.

