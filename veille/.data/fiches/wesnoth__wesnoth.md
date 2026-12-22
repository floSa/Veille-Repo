---
schema: 1
depot: wesnoth/wesnoth
source_readme_sha: 37539c6ba20f53e7
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# wesnoth/wesnoth

> **Jeu de stratégie tactique au tour par tour**, libre, en solo ou multijoueur.

## Le problème
Les jeux tactiques sont souvent fermés : on ne peut ni les modifier ni y ajouter ses campagnes.

## Ce que ça fait vraiment
Un moteur C++ gère l'interface, l'IA et l'éditeur de cartes.
Le contenu (unités, campagnes) est décrit en WML et en Lua dans `data`.
Multijoueur en ligne ou sur un même poste, et jeu contre l'IA.
Cartes, ères et campagnes créées par la communauté.

## Comment c'est branché
```mermaid
flowchart TD
  CMAKE["CMakeLists.txt"] --> GUI["src gui"]
  SCONS["SConstruct et scons"] --> GUI
  PO["po traductions"] --> GUI
  LUA["src scripting"] --> CORE["data core"]
  CORE --> CAMP["data campaigns"]
  AI["src ai"] --> DAI["data ai"]
```

## Essayer
Aucune commande documentée dans le README : installation par Steam, itch.io, Mac App Store, SourceForge ou Flatpak ; la compilation est décrite dans INSTALL.

## Coût et pièges
Gratuit, dons acceptés. Code sous GPL v2+ ; les nouvelles contributions artistiques sont en CC BY-SA 4.0. Le portage iOS n'est plus maintenu, l'Android est en alpha.

## Ce que ce n'est pas
Ce n'est pas un moteur de jeu générique ni un environnement d'apprentissage par renforcement.
La contribution attendue est surtout en C++ (C++14 et au-delà), en art et en tests de jeu.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : c'est un jeu à jouer, sans apport pour un travail data, IA ou MLOps.

