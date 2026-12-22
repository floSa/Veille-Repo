---
schema: 1
depot: Vita3K/Vita3K
source_readme_sha: 6cd23ada8cefa2df
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Vita3K/Vita3K

> **Émulateur PlayStation Vita** expérimental pour Windows, Linux, macOS et Android.

## Le problème
Les jeux et homebrews Vita sont liés à une console arrêtée.
Cet émulateur les fait tourner sur d'autres machines.

## Ce que ça fait vraiment
Émule le processeur, le GPU (OpenGL ou Vulkan), l'audio, le noyau et les modules système.
Exécute la plupart des homebrews et des jeux commerciaux, d'après le README.
Interface graphique et outils de génération de modules.

## Comment c'est branché
```mermaid
flowchart TD
  CORE["Emulator Core"] --> CPU["CPU Emulation"]
  CPU --> MEM["Memory Management"]
  CORE --> R["Renderer"]
  CORE --> K["Kernel & System Modules"]
  CORE --> IO["I/O and Filesystem"]
  CORE --> GUI["User Interface"]
```

## Essayer
Aucune commande documentée : télécharger un build ; la compilation est décrite dans building.md.

## Coût et pièges
Gratuit, GPL-2.0. Exige des pilotes graphiques à jour et, sous Windows, le redistribuable Visual C++.
Il faut ses propres dumps de jeux.

## Ce que ce n'est pas
Projet à un stade précoce : plantages, glitches et performances faibles attendus.
Sans lien avec Sony.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer : émulation console, sans rapport avec la data ou l'IA.

