---
schema: 1
depot: Yuzhii0718/bl-mt798x-dhcpd
source_readme_sha: 07223454de066bf9
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# Yuzhii0718/bl-mt798x-dhcpd

> **U-Boot et ATF modifiés pour routeurs MediaTek mt798x, avec DHCP et interface web de secours.**

## Le problème
Récupérer un routeur après un flash raté demande souvent un câble série et un réseau configuré à la main.
Le bootloader d'origine offre peu d'outils de sauvegarde.

## Ce que ça fait vraiment
`Makefile` et `menuconfig` pilotent la construction du FIP, du BL2 et des tables GPT, carte par carte.
L'interface de secours sauvegarde la flash, met à jour le firmware, gère l'environnement et les volumes UBI.
Des profils de surfréquence optionnels existent pour mt7981 et mt7986. GitHub Actions peut compiler à la place du poste local.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile et Kconfig"] --> BS["build.sh - FIP"]
  MK --> CA["compile_atf.sh - BL2"]
  MK --> GG["generate_gpt.sh"]
  BS --> UB["uboot-mtk-20250711"]
  CA --> ATF["atf-20250711"]
  GG --> MGPT["mt798x_gpt"]
  BS --> OUT["output - binaires"]
  CA --> OUT
```

## Essayer
```bash
sudo apt install gcc-aarch64-linux-gnu build-essential flex bison libssl-dev device-tree-compiler qemu-user-static nodejs npm
make menuconfig
make
```

## Coût et pièges
Un bootloader mal flashé peut rendre le routeur inutilisable ; sauvegarder toute la flash avant.
La génération GPT exige Python 2.7, et la surfréquence est signalée comme très risquée.

## Ce que ce n'est pas
Pas un firmware de routeur : OpenWrt ou ImmortalWrt restent à installer.
Pas compatible avec tout matériel ; la partie MTMIPS est réservée aux tests.

## Alternatives
uboot-mt7621-dhcpd : recommandé par le README pour les appareils mt7621.

## Pour toi
À ignorer sauf si tu possèdes un routeur mt798x : c'est de l'embarqué réseau, sans lien avec la data ou le MLOps.

