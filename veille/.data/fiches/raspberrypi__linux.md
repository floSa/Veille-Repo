---
schema: 1
depot: raspberrypi/linux
source_readme_sha: 24ba2eaafae1410c
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# raspberrypi/linux

> **Noyau Linux maintenu pour les cartes Raspberry Pi, destiné aux développeurs système.**

## Le problème
Le matériel Raspberry Pi demande des pilotes et configurations qu'il faut suivre au fil des versions du noyau.

## Ce que ça fait vraiment
Fournit l'arbre du noyau avec branches `rpi-*`, pilotes et architecture ARM. Kconfig pilote la compilation.

## Comment c'est branché
```mermaid
flowchart TD
  CFG["Makefile et Kconfig"] --> K["kernel/"]
  ARM["arch/arm64/"] --> K
  DRV["drivers/"] --> K
  K --> FS["fs/"]
  K --> NET["net/"]
  INC["include/"] --> DRV
```

## Essayer
```bash
make htmldocs
```

## Coût et pièges
Gratuit. Compiler un noyau prend du temps et un noyau mal configuré peut empêcher le démarrage.

## Ce que ce n'est pas
Pas un système d'exploitation complet ni le noyau amont. Le README est celui du noyau générique, sans guide Raspberry Pi.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Inutile sauf pilote ou réglage noyau sur un Pi : le système fourni suffit pour de l'inférence embarquée.

