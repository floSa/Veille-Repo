---
schema: 1
depot: luanti-org/luanti
source_readme_sha: c2b3cf8420dfbc07
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# luanti-org/luanti

> **Moteur de jeu voxel libre, extensible en Lua, pour joueurs et créateurs de jeux.**

## Le problème
Créer un jeu en blocs ou un serveur moddable sans dépendre d'un jeu propriétaire.

## Ce que ça fait vraiment
Moteur C++ (ex-Minetest) avec client, serveur dédié et solo. Jeux et mods s'écrivent en Lua. Le serveur fait autorité, génère le monde et le persiste (fichiers, SQLite3, LevelDB, PostgreSQL, Redis). Rendu via une base dérivée d'Irrlicht.

## Comment c'est branché
```mermaid
flowchart TD
  M["main.cpp"] --> CL["clientlauncher.cpp"]
  M --> S["server.cpp"]
  CL --> G["game.cpp"]
  S --> E["emerge.cpp"]
  S --> DB["database.cpp"]
  S --> LUA["scripting_server.cpp"]
  S --> NET["networkprotocol.cpp"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie aux guides de compilation et Docker.

## Coût et pièges
Gratuit. La licence n'est pas identifiée par GitHub : la vérifier avant réutilisation.

## Ce que ce n'est pas
Pas un jeu complet unique : c'est un moteur, le contenu vient des jeux et mods. Pas un environnement d'apprentissage par renforcement documenté.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Sans rapport avec un travail data ou MLOps, hormis comme terrain de jeu pour du scripting Lua.

