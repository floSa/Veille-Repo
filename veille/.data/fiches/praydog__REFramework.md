---
schema: 1
depot: praydog/REFramework
source_readme_sha: 6bdb249061ecd17c
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# praydog/REFramework

> **Framework de modding** et de scripts pour les jeux RE Engine, avec prise en charge VR.

## Le problème
Modifier ou étendre ces jeux sans accès à leurs objets internes demande de la rétro-ingénierie à chaque fois.

## Ce que ça fait vraiment
Intercepte des méthodes du jeu et expose des objets typés à des scripts Lua et des plugins (dont C#). Inclut VR 6DOF, vue à la première personne, caméra libre, correctifs de plantages et de saccades, et un explorateur d'objets en mode développeur.

## Comment c'est branché
```mermaid
flowchart TD
  author["Auteur de mod"] --> plugin["PluginManager.cpp"]
  author --> lua["Scripts Lua"]
  plugin --> api["API.cpp"]
  plugin --> comp["Compiler.cs"]
  hook["HookManager.cpp"] --> game["Jeu RE Engine"]
  hook --> types["RETypeDB.cpp"]
  sdk["SDK.cpp"] --> types
```

## Essayer
```bash
WINEDLLOVERRIDES="dinput8.dll=n,b" %command%
```
Option Steam pour Proton ; sous Windows, copier `dinput8.dll` dans le dossier du jeu.

## Coût et pièges
Gratuit, mais il faut posséder le jeu. La VR demande SteamVR ou OpenXR.

## Ce que ce n'est pas
Pas un moteur ni un outil hors jeux RE Engine. Il injecte une DLL dans le jeu, à éviter là où l'éditeur l'interdit.

## Alternatives
Aucune nommée comme substitut dans le README.

## Pour toi
À ignorer : modding de jeux vidéo, sans usage en data ou MLOps.

