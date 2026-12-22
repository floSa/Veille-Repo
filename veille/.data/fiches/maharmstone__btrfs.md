---
schema: 1
depot: maharmstone/btrfs
source_readme_sha: f95fc7ce20cb1858
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# maharmstone/btrfs

> **Pilote Windows qui lit et écrit le système de fichiers Linux Btrfs.**

## Le problème
Windows ne sait pas monter un volume Btrfs, ce qui gêne en double démarrage.

## Ce que ça fait vraiment
Réimplémente Btrfs de zéro : lecture, écriture, RAID, compression, instantanés, envoi et réception de sous-volumes.
Ajoute une extension de l'explorateur et `mkbtrfs.exe` pour formater.
Associe les utilisateurs Linux à ceux de Windows via le registre.

## Comment c'est branché
```mermaid
flowchart TD
  shell["shellext/main.cpp"] --> btrfs["btrfs.c"]
  mk["mkbtrfs.c"] --> btrfs
  btrfs --> read["read.c"]
  btrfs --> write["write.c"]
  read --> tree["treefuncs.c"]
  write --> tree
  tree --> ext["extent-tree.c"]
```

## Essayer
```bash
choco install winbtrfs
scoop bucket add nonportable
scoop install winbtrfs-np -g
```

## Coût et pièges
Gratuit sous LGPL. Secure Boot peut bloquer le chargement et demander une modification du registre.
L'auteur décline toute responsabilité : garde des sauvegardes.

## Ce que ce n'est pas
Pas le code du noyau Linux, et pas de gestion des quotas ni de défragmentation pour l'instant.
Le volume n'apparaît pas dans le gestionnaire de disques.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf double démarrage avec des données en Btrfs : un pilote noyau tiers ne se justifie que dans ce cas.

