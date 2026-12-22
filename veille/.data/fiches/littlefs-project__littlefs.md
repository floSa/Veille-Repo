---
schema: 1
depot: littlefs-project/littlefs
source_readme_sha: 567ca1c81fa0fde6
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

# littlefs-project/littlefs

> **Un petit système de fichiers résistant aux coupures**, pour la mémoire flash des microcontrôleurs.

## Le problème
Une coupure de courant pendant une écriture peut corrompre la flash, qui s'use aussi inégalement.

## Ce que ça fait vraiment
Copie sur écriture : après une coupure, le dernier état valide est retrouvé.
Répartit l'usure sur les blocs et contourne les blocs défectueux.
RAM bornée, sans récursion illimitée, en C99 ; tu fournis les fonctions lecture, écriture, effacement et synchronisation.

## Comment c'est branché
```mermaid
flowchart TD
  app["Application"] --> cfg["struct lfs_config"]
  cfg --> core["lfs.c"]
  core --> util["lfs_util.c"]
  core --> bd["fonctions de bloc utilisateur"]
  tests["tests/"] --> core
  emu["bd/ émulation"] --> tests
```

## Essayer
```bash
make test
./scripts/test.py --help
```

## Coût et pièges
Gratuit, BSD-3-Clause. Si `sync` ne vide pas les caches, l'intégrité n'est plus garantie. 652 issues ouvertes.

## Ce que ce n'est pas
Ce n'est pas un système lisible nativement par un PC.
Ce n'est pas un pilote de flash.

## Alternatives
- SPIFFS : probablement plus performant sur de petites mémoires, avec usure statique.
- ChaN's FatFs : interopérable avec les PC mais non résistant aux coupures.
- Dhara : couche de traduction pour flash NAND.

## Pour toi
À ignorer, sauf projet embarqué de collecte de données sur capteur.

