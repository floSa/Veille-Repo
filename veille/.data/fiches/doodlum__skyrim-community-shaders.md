---
schema: 1
depot: doodlum/skyrim-community-shaders
source_readme_sha: f4908813fb9db813
ecrite_le: 2026-12-22
nature: extension
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# doodlum/skyrim-community-shaders

> **Plugin SKSE ajoutant des effets graphiques à Skyrim, ici documenté pour les compilateurs.**

## Le problème
Le rendu d'origine de Skyrim est limité. Ajouter des effets demande de modifier le moteur et ses shaders.

## Ce que ça fait vraiment
`src/` contient le rendu différé, les modules de `src/Features` et un menu. Chaque module a ses ressources dans `features/` et ses shaders HLSL dans `package/Shaders`. CMake et vcpkg compilent et empaquettent le tout, en paquet complet ou par fonction.

## Comment c'est branché
```mermaid
flowchart TD
  VC["vcpkg.json"] --> CM["CMakeLists.txt"]
  CM --> DEF["src/Deferred.cpp"]
  FEA["src/Features"] --> DEF
  FEA --> SH["package/Shaders"]
  FD["features/"] --> FEA
  MEN["src/Menu"] --> FEA
```

## Essayer
```bash
git clone https://github.com/doodlum/skyrim-community-shaders.git --recursive
cd skyrim-community-shaders
cmake --preset ALL
cmake --build --preset ALL
```

## Coût et pièges
Windows, Visual Studio Community 2026, CMake 4.2+, vcpkg au commit de `vcpkg.json`, et Address Library for SKSE côté joueur. La compilation Docker exige des conteneurs Windows.

## Ce que ce n'est pas
Pas une bibliothèque graphique réutilisable hors du jeu. La licence GPL-3.0 comporte des exceptions pour le modding, et le logo n'est pas couvert.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car c'est du rendu C++ et HLSL lié à un seul jeu, sans lien avec la data ou l'IA.

