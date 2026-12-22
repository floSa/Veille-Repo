---
schema: 1
depot: CorsixTH/CorsixTH
source_readme_sha: adce0d4500d91265
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# CorsixTH/CorsixTH

> **Réimplémentation libre du jeu Theme Hospital** pour les systèmes actuels.

## Le problème
Le jeu d'origine est difficile à faire tourner sur les machines récentes.

## Ce que ça fait vraiment
Un moteur C++ charge la logique de jeu écrite en Lua.
La campagne solo est jouable en entier, avec 4k, zoom, sous-titres et éditeur de cartes.
Des outils annexes servent à l'édition de niveaux, aux animations et à la documentation.

## Comment c'est branché
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> SRC["CorsixTH/Src"]
  SRC --> LUA["CorsixTH/Lua"]
  LUA --> BMP["CorsixTH/Bitmap"]
  LUA --> CAMP["CorsixTH/Campaigns"]
  LT["CorsixTH/Luatest"] --> LUA
  LE["LevelEdit"] --> CAMP
```

## Essayer
Aucune commande documentée. Installateurs, AppImage, Flatpak et Snap sont proposés.

## Coût et pièges
Les données du jeu d'origine sont obligatoires (CD, GOG ou EA).

## Ce que ce n'est pas
Pas de multijoueur ni d'hôpitaux concurrents pilotés par l'ordinateur.
Ce n'est pas une version officielle du jeu.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Un jeu, sans intérêt métier ; à lire seulement comme exemple d'intégration de Lua dans C++.

