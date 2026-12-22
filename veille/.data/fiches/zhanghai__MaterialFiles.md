---
schema: 1
depot: zhanghai/MaterialFiles
source_readme_sha: 4ebe04403776748c
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# zhanghai/MaterialFiles

> **Gestionnaire de fichiers** Android open source au style Material Design.

## Le problème
Les gestionnaires de fichiers répandus sont souvent propriétaires, même quand on leur donne le root.

## Ce que ça fait vraiment
Navigation par fil d'Ariane, archives, accès root.
Serveurs FTP, SFTP, SMB et WebDAV.
Gère liens symboliques, permissions et contexte SELinux par appels système Linux.

## Comment c'est branché
```mermaid
flowchart TD
  G["app/build.gradle"] --> SRC["app/src"]
  C["app/CMakeLists.txt : natif"] --> SRC
  M["mime/generate-code.sh"] --> SRC
  A["art/generate-png.sh"] --> SRC
  U["utils : thèmes"] --> SRC
  F["fastlane/metadata"] --> G
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit, Android 5.0 minimum.

## Ce que ce n'est pas
Pas un remplacement du DocumentsUI d'Android, dont il dépend pour l'accès à la carte SD.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Ignorer : utilitaire mobile, sans lien avec ton métier.

