---
schema: 1
depot: geode-sdk/geode
source_readme_sha: b036f5fa1f8c27b7
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# geode-sdk/geode

> **Chargeur de mods et SDK de modding pour le jeu Geometry Dash.**

## Le problème
Les chargeurs qui injectent seulement des DLL laissent les mods entrer en conflit.

## Ce que ça fait vraiment
Le chargeur découvre et gère les mods, installe les hooks et distribue les événements.
Une API de modification en C++ permet de remplacer des méthodes du jeu.
Il apporte réglages, stockage local, interface Cocos2d et téléchargement de mods.

## Comment c'est branché
```mermaid
flowchart TD
  GD["Geometry Dash"] --> LOAD["load.cpp"]
  LOAD --> REG["Mod.hpp"]
  LOAD --> EV["Dispatch.hpp"]
  API["Modify.hpp"] --> HOOK["VMTHookManager.cpp"]
  HOOK --> REG
  HOOK --> GD
  DL["DownloadManager.cpp"] --> REG
```

## Essayer
Aucune commande documentée. L'installation est décrite dans la documentation en ligne.

## Coût et pièges
Il faut posséder Geometry Dash et écrire les mods en C++.

## Ce que ce n'est pas
Pas un mod en soi ni un outil générique : tout est lié à Geometry Dash.

## Alternatives
Aucun chargeur concurrent n'est nommé dans le README.

## Pour toi
À ignorer, car c'est du modding de jeu, sans application à l'IA ni au MLOps.

