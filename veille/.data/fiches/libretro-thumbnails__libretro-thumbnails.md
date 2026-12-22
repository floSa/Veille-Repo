---
schema: 1
depot: libretro-thumbnails/libretro-thumbnails
source_readme_sha: 90622f1b2d78cb78
ecrite_le: 2026-12-22
nature: dataset
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# libretro-thumbnails/libretro-thumbnails

> **Collection de vignettes** de jeux pour RetroArch, rangée en un sous-dépôt par console.

## Le problème
Sans images, les listes de jeux de RetroArch sont difficiles à parcourir.

## Ce que ça fait vraiment
Rassemble jaquettes, logos, captures et écrans-titres nommés selon le jeu. Le dépôt parent pointe vers les sous-dépôts ; des scripts les mettent à jour et construisent les index. Des règles encadrent les contributions.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> UM["update_modules.sh"]
  MK --> GM[".gitmodules"]
  UM --> GM
  GM --> SUB["Sous-dépôts par console"]
  SUB --> RET["Dossier thumbnails de RetroArch"]
```

## Essayer
```bash
cd ~/.config/retroarch
git clone --recursive --depth=1 http://github.com/libretro-thumbnails/libretro-thumbnails.git thumbnails
git submodule update --recursive --remote --init --force
```

## Coût et pièges
Le clonage complet de tous les sous-modules est volumineux. Le serveur de vignettes se met à jour environ tous les deux jours.

## Ce que ce n'est pas
Pas un jeu de données libre de droits : les visuels appartiennent aux éditeurs, et aucune licence n'est déclarée.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer comme corpus d'images, car les droits des visuels interdisent d'en faire un jeu d'entraînement sereinement.

