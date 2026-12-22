---
schema: 1
depot: libsdl-org/SDL
source_readme_sha: 41ba193be9281590
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [matière insuffisante]
verdict: ignorer
---

# libsdl-org/SDL

> **Bibliothèque C multiplateforme** d'accès au graphisme, au son et aux entrées, pour jeux et émulateurs.

## Le problème
Écrire fenêtres, audio et manettes pour chaque système demande autant de code spécifique.

## Ce que ça fait vraiment
Expose une API unique (`include/SDL3`) avec de nombreux backends par plateforme.
Couvre vidéo, rendu 2D, API GPU, audio, entrées, fichiers et threads.
La gestion des manettes s'appuie sur HIDAPI.

## Comment c'est branché
```mermaid
flowchart TD
  API["include/SDL3"] --> CORE["src/SDL.c"]
  CORE --> VID["src/video"]
  CORE --> AUD["src/audio"]
  CORE --> INP["src/joystick"]
  VID --> REN["src/render"]
  VID --> GPU["src/gpu"]
  INP --> HID["src/hidapi"]
```

## Essayer
Aucune commande documentée dans le README ; voir INSTALL.md.

## Coût et pièges
Gratuit, licence zlib. Compilation native par plateforme.

## Ce que ce n'est pas
Pas un moteur de jeu.
La branche actuelle est SDL3 : ne pas supposer la compatibilité avec SDL2.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour la data, car elle ne sert qu'au multimédia natif ; elle apparaît indirectement dans certaines bibliothèques de visualisation ou de simulation.

