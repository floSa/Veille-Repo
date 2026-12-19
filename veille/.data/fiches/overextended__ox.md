---
schema: 1
depot: overextended/ox
source_readme_sha: 5d6f114a57271c50
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# overextended/ox

> Boîte à outils Lua et TypeScript pour développeurs de serveurs FiveM, compatible avec ESX et QBCore.

## Le problème
Les ressources FiveM répètent le même code (menus, callbacks, zones) et dépendent souvent d'un framework imposé.

## Ce que ça fait vraiment
Fournit une bibliothèque `imports/` et des ressources Lua (callbacks, zones, menus, journaux). Une interface React en `web/` sert les menus. Un noyau serveur TypeScript (`src/`) gère base de données et anticheat. `package/` publie les types sur npm. Se télécharge en zip depuis les releases.

## Comment c'est branché

```mermaid
flowchart TD
  A["init.lua"] --> B["resource/server.lua"]
  A --> C["resource/client.lua"]
  D["imports/"] --> B
  C --> E["web/src/App.tsx"]
  B --> F["src/server.ts"]
  F --> G["src/database/server/sqlite.ts"]
```

## Essayer
Aucune commande documentée. Le README renvoie à une archive : https://github.com/overextended/ox_lib/releases/latest/download/ox_lib.zip et au paquet npm `@overextended/ox_lib`.

## Coût et pièges
Gratuit. Il faut un serveur FiveM existant. Licence LGPL-3.0 et accord de contribution (CLA) à lire avant de contribuer.

## Ce que ce n'est pas
Ce n'est pas un framework complet de jeu : il cohabite avec ESX ou QBCore. Il ne sert à rien hors FiveM.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : outillage de serveurs de jeu FiveM, sans lien avec un travail data, IA ou MLOps.

