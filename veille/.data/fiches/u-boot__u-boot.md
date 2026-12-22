---
schema: 1
depot: u-boot/u-boot
source_readme_sha: ef3f1c3c7071d8a8
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# u-boot/u-boot

> **Chargeur de démarrage** pour cartes embarquées PowerPC, ARM, MIPS et autres.

## Le problème
Une carte embarquée a besoin d'initialiser son matériel avant de pouvoir lancer un système.

## Ce que ça fait vraiment
Initialise et teste le matériel, charge et lance du code, notamment Linux avec son device tree.
Démarrage par réseau ou disque, commandes de console extensibles, configurations par carte dans `configs/`.
Une cible sandbox permet de le compiler sous Linux.

## Comment c'est branché
```mermaid
flowchart TD
  mon["common/main.c"] --> boot["bootm.c"]
  boot --> fdt["fdt.c"]
  mon --> net["api_net.c"]
  mon --> disk["api_storage.c"]
  mon --> usb["cmd/usb_mass_storage.c"]
  usb --> gad["f_mass_storage.c"]
```

## Essayer
```bash
cd u-boot
make TQM823L_defconfig
```

## Coût et pièges
Il faut la carte cible et sa chaîne de compilation croisée. Licence non identifiée par GitHub : la vérifier.

## Ce que ce n'est pas
Ce n'est pas un système d'exploitation.
Un mauvais flashage peut rendre une carte inutilisable, et le support varie selon les cartes.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf déploiement d'inférence sur du matériel embarqué dont tu gères toi-même l'image de démarrage.

