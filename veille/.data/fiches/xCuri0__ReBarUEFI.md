---
schema: 1
depot: xCuri0/ReBarUEFI
source_readme_sha: ffe96351fff06a42
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [GPU]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dernier commit ancien, mainteneur unique]
verdict: surveiller
---

# xCuri0/ReBarUEFI

> **Pilote UEFI** activant le Resizable BAR sur des cartes mères qui ne le proposent pas.

## Le problème
Sans Resizable BAR, certains GPU perdent des performances, Intel Arc en particulier.

## Ce que ça fait vraiment
Un module DXE ajouté au firmware remplace une fonction d'allocation PCI pour fixer la taille du BAR.
`ReBarState` écrit la taille voulue en NVRAM.
Des correctifs UEFIPatch lèvent des limites du firmware.

## Comment c'est branché
```mermaid
flowchart TD
  S["ReBarState.cpp"] --> R["ReBar.c"]
  I["ReBarDxe.inf"] --> R
  B["buildffs.py"] --> I
  P["patches.txt"] --> R
  C["CMakeLists.txt"] --> S
```

## Essayer
Aucune commande documentée : suivre le wiki, puis lancer `buildffs.py` dans une arborescence edk2 pour compiler.

## Coût et pièges
Il faut flasher un firmware modifié : risque de carte mère inutilisable.
4G Decoding activé et CSM désactivé sont nécessaires.

## Ce que ce n'est pas
Ce n'est pas un réglage logiciel sous Windows.
Sous Linux, un noyau récent peut redimensionner les BAR sans toucher au BIOS.

## Alternatives
- NvStrapsReBar : pour les GPU NVIDIA Turing, cité dans le README.

## Pour toi
À surveiller seulement si tu équipes une vieille station de calcul GPU ; essayer d'abord la voie Linux sans flash.

