---
schema: 1
depot: libretro/Lakka-LibreELEC
source_readme_sha: de0aa6b0063086b2
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# libretro/Lakka-LibreELEC

> **Distribution** Linux légère qui transforme un petit ordinateur en console de jeux rétro.

## Le problème
Configurer soi-même des émulateurs sur une petite machine est long.

## Ce que ça fait vraiment
Repose sur RetroArch : on copie ses ROM sur la carte SD, on branche une manette et on joue.
Offre rembobinage, branchement à chaud des manettes et diffusion vidéo.
Le dépôt est un système de build qui compile des paquets en image pour la carte choisie.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile et build_all.sh"] --> SC["scripts"]
  MK --> DI["distributions/Lakka"]
  DI --> PJ["projects/RPi et Rockchip"]
  DI --> PL["packages/lakka"]
  PL --> PS["packages/sysutils"]
  TL["tools/mkpkg"] --> PL
```

## Essayer
Aucune commande documentée. Suivre les instructions de lakka.tv/get.

## Coût et pièges
Gratuit, matériel à acheter.
Certains émulateurs interdisent la commercialisation, et les ROM posent un problème de droits.

## Ce que ce n'est pas
Pas un catalogue de jeux.
Aucune licence globale détectée sur ce dépôt.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : loisir rétro sans rapport avec la donnée ou le ML.

