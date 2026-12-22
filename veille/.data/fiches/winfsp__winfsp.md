---
schema: 1
depot: winfsp/winfsp
source_readme_sha: 118922176cf92831
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: surveiller
---

# winfsp/winfsp

> **Plateforme pour écrire des systèmes de fichiers Windows en espace utilisateur, type FUSE.**

## Le problème
Exposer un stockage comme un lecteur Windows impose d'écrire un pilote noyau.
C'est difficile et une erreur fait planter la machine.

## Ce que ça fait vraiment
Un pilote noyau reçoit les requêtes et une DLL les transmet à tes rappels.
API native, FUSE2, FUSE3 et .NET.
Fournit MEMFS comme exemple, un lanceur de services et une intégration à l'explorateur ; Windows 7 à 11, x86, x64, ARM64.

## Comment c'est branché
```mermaid
flowchart TD
  DRV["src/sys/driver.c"] --> IOQ["src/sys/ioq.c"]
  IOQ --> FS["src/dll/fs.c"]
  FS --> OP["src/dll/fsop.c"]
  FUSE["src/dll/fuse/fuse.c"] --> FS
  NET["FileSystemHost.cs"] --> LIB["src/dll/library.c"]
  MEM["tst/memfs/memfs.cpp"] --> LIB
```

## Essayer
```bash
net use X: \\memfs64\test
net use X: /delete
```

## Coût et pièges
GPLv3 avec exception pour les logiciels libres ; un produit propriétaire doit prendre la licence commerciale.
Installer l'option « Developer » pour obtenir en-têtes et MEMFS.

## Ce que ce n'est pas
Pas un système de fichiers prêt à l'emploi pour le cloud ou le réseau.
Rien pour Linux ou macOS.

## Alternatives
Aucune citée dans le README ; FUSE sert de comparaison côté Linux.

## Pour toi
À garder en tête si tu dois monter un stockage de données comme lecteur sous Windows ; sinon hors sujet.

