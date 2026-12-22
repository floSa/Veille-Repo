---
schema: 1
depot: armbian/build
source_readme_sha: dcd6850554817b1f
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# armbian/build

> **Framework de construction d'images** Debian ou Ubuntu pour cartes mono-processeur et systèmes embarqués.

## Le problème
Produire une image Linux adaptée à une carte précise impose d'assembler noyau, chargeur et système à la main.

## Ce que ça fait vraiment
Construit noyau, bootloader et système de fichiers en image, en natif, en croisé ou en conteneur, pour x86_64, aarch64, armhf et riscv64. Applique les correctifs par carte et génère des matrices de CI.

## Comment c'est branché
Schéma simplifié d'après le diagramme.
```mermaid
flowchart TD
  op["Opérateur"] --> fw["compile.sh"]
  fw --> kern["Noyau"]
  fw --> boot["Bootloader"]
  fw --> root["Système de fichiers"]
  fw --> img["Image OS"]
  patch["patching.py"] --> conf["patching_config.py"]
```

## Essayer
```bash
git clone https://github.com/armbian/build
cd build
./compile.sh
```

## Coût et pièges
8 Go de RAM, environ 50 Go de disque et droits root. Hôte natif Debian 13 ou Armbian, sinon Docker.

## Ce que ce n'est pas
Pas la voie pour simplement flasher une carte : Armbian Imager fournit des images prêtes.

## Alternatives
Aucune nommée comme substitut dans le README.

## Pour toi
À surveiller si tu fais de l'inférence en périphérie sur des cartes ARM et dois maîtriser l'image.

