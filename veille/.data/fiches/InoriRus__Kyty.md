---
schema: 1
depot: InoriRus/Kyty
source_readme_sha: 50dd14be660334ea
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [GPU]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# InoriRus/Kyty

> Émulateur PS4 et PS5 à un stade précoce, pour curieux d'émulation sous Windows.

## Le problème
Exécuter un jeu ou un programme PS4 ou PS5 sans la console demande un émulateur.
La plateforme est complexe et peu couverte.

## Ce que ça fait vraiment
Il lance quelques jeux PS4 simples et des homebrews PS5.
L'auteur signale des défauts graphiques, des plantages, des blocages et un faible nombre d'images par seconde.
L'audio, la vidéo MP4, le réseau et le multi-utilisateur manquent.
Le dossier de sauvegarde et les réglages système sont codés en dur.

## Comment c'est branché
```mermaid
flowchart TD
  bld["_Build"] --> cm["source/CMakeLists.txt"]
  cm --> launcher["source/launcher"]
  launcher --> emu["source/emulator"]
  emu --> lib["source/lib"]
  lib --> tp["source/3rdparty"]
  lib --> inc["source/include"]
```

## Essayer
Aucune commande documentée : le README liste seulement les chaînes de compilation et les versions requises.

## Coût et pièges
Gratuit ; Windows 10 x64, Vulkan SDK 1.2.198.1 et Qt 5.15.0 requis, avec la variable Qt5_DIR.
Le compilateur MSVC n'est pas pris en charge.

## Ce que ce n'est pas
Pas un émulateur capable de faire tourner le catalogue commercial.
Pas un projet actif récemment : dernier push en mai 2024.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : projet de rétro-ingénierie graphique en C++, sans lien avec la data ou le MLOps et sans activité récente.

