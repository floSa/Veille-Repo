---
schema: 1
depot: RT-Thread/rt-thread
source_readme_sha: 8ad7735f097cf9b3
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# RT-Thread/rt-thread

> **Système temps réel** open source pour microcontrôleurs et objets connectés, écrit en C.

## Le problème
Sur microcontrôleur, gérer à la main tâches, synchronisation et pilotes devient vite ingérable.

## Ce que ça fait vraiment
Noyau avec ordonnancement, sémaphores, files de messages, mémoire et temporisateurs.
Composants optionnels : système de fichiers, console FinSH, réseau, périphériques.
Une version Nano tient en 3 Ko de Flash et 1,2 Ko de RAM.
Des BSP couvrent près de 200 cartes, et un BSP QEMU permet d'essayer sans matériel.

## Comment c'est branché
```mermaid
flowchart TD
  APP["Applications"] --> K["Noyau src/"]
  CMP["components"] --> K
  PKG["Paquets logiciels"] --> K
  BSP["bsp"] --> K
  CPU["libcpu"] --> BSP
  BSP --> DRV["Pilotes"]
```

## Essayer
Aucune commande documentée dans le README : voir le guide de démarrage QEMU avec l'outil Env.

## Coût et pièges
Gratuit. Il faut une chaîne GCC, Keil ou IAR (ces deux dernières commerciales) et souvent une carte.

## Ce que ce n'est pas
Pas un Linux embarqué. La taille minimale vaut pour le noyau seul, sans composants.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, car l'embarqué temps réel sort du champ data et MLOps, hors projet d'IA sur microcontrôleur.

