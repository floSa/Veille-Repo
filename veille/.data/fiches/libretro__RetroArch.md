---
schema: 1
depot: libretro/RetroArch
source_readme_sha: d4d54b459f3ba449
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

# libretro/RetroArch

> **Interface de référence** pour l'API libretro : lance émulateurs et moteurs de jeu.

## Le problème
Chaque émulateur gère à sa façon vidéo, audio, manettes et plateformes.

## Ce que ça fait vraiment
Charge des « cores » libretro sous forme de bibliothèques dynamiques et gère entrées, audio, vidéo et cycle de vie.
Ajoute shaders, rembobinage, enregistrement et réduction de latence.
Porté sur une très large liste de plateformes.

## Comment c'est branché
```mermaid
flowchart TD
  CMD["command.c"] --> CFG["configuration.c"]
  CMD --> CNT["content.h"]
  CNT --> RT["core runtime"]
  CFG --> OPT["core options"]
  OPT --> RT
  RT --> AUD["audio_driver.c"]
  RT --> VID["gfx/"]
```

## Essayer
Aucune commande documentée ; les binaires sont sur le buildbot.

## Coût et pièges
Gratuit, GPL-3.0. Il faut fournir un core libretro et du contenu. Près de 3 000 issues ouvertes.

## Ce que ce n'est pas
Pas un émulateur à lui seul.
Aucun jeu n'est fourni.

## Alternatives
Aucune nommée comme alternative dans le README.

## Pour toi
À ignorer : loisir d'émulation, sans lien avec la data.

