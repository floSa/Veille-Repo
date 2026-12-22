---
schema: 1
depot: flyinghead/flycast
source_readme_sha: 956b43a35c6f095d
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# flyinghead/flycast

> **Émulateur multiplateforme** Dreamcast, Naomi et Atomiswave, dérivé de reicast, pour joueurs.

## Le problème
Ces consoles et bornes Sega ne sont plus commercialisées.
Leurs jeux demandent un émulateur pour tourner sur du matériel actuel.

## Ce que ça fait vraiment
Le dossier `core/` émule le matériel, le rendu (Vulkan, OpenGL) et le réseau.
Chaque dossier de `shell/` l'adapte à une plateforme : Android, libretro, Linux, Apple, Switch.
Des builds sont publiés, et le support iOS a été abandonné.

## Comment c'est branché
```mermaid
flowchart TD
  M["CMakeLists.txt"] --> H["core/hw"]
  H --> R["core/rend"]
  H --> N["core/network"]
  A["shell/android-studio"] --> H
  L["shell/libretro"] --> H
```

## Essayer
```bash
git clone --recursive https://github.com/flyinghead/flycast.git
cd flycast
mkdir build && cd build
cmake ..
make
```

## Coût et pièges
La compilation demande SDL2, libcurl, libudev et CMake.
Licence GPL-2.0 ; les jeux ne sont pas fournis.

## Ce que ce n'est pas
Ce n'est pas une source de jeux ni de BIOS.
Aucune version iOS n'est maintenue.

## Alternatives
Aucune nommée dans le README hormis reicast, dont il dérive.

## Pour toi
À ignorer pour le travail : c'est du loisir rétro, sans lien avec la data ou l'IA.

