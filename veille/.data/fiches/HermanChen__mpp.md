---
schema: 1
depot: HermanChen/mpp
source_readme_sha: a7cc86fba3bc524e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# HermanChen/mpp

> **Bibliothèque de décodage et d'encodage vidéo matériel pour puces Rockchip.**

## Le problème
Exploiter le matériel vidéo d'une puce Rockchip demande de générer les registres et de gérer les tampons soi-même.

## Ce que ça fait vraiment
Expose l'API MPI, analyse les flux avec des parseurs par codec, puis la couche HAL programme le matériel. Couvre les puces RK29 à RK3588 et les RV11xx, tous les formats matériels sauf VC1. Trois modes de gestion mémoire pour le décodeur.

## Comment c'est branché
```mermaid
flowchart TD
  TEST["test/ mpi_dec"] --> MPI["mpp/mpi.c"]
  MPI --> COD["mpp/codec/"]
  COD --> HAL["mpp/hal/"]
  COD --> VP["mpp/vproc/"]
  HAL --> OSAL["osal/"]
```

## Essayer
Aucune commande documentée : le README indique un build CMake hors des sources, sans la détailler.

## Coût et pièges
Matériel Rockchip indispensable. Le support Windows n'est plus maintenu. Le dépôt officiel est `rockchip-linux/mpp`, celui-ci est celui de développement.

## Ce que ce n'est pas
Ce n'est pas un codec logiciel ni un framework multimédia complet : OpenMax, GStreamer ou libva se placent au-dessus.

## Alternatives
- rockchip-linux/mpp : le dépôt officiel.

## Pour toi
Ignorer, sauf pipeline vidéo sur carte Rockchip en périphérie, car il n'a d'intérêt que sur ce matériel.

