---
schema: 1
depot: backuppc/backuppc
source_readme_sha: 411c3b23df2a903f
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# backuppc/backuppc

> **Serveur de sauvegarde** sur disque pour parcs Linux, Windows et macOS, pour administrateurs.

## Le problème
Sauvegarder de nombreux postes duplique les mêmes fichiers et impose souvent un agent sur chaque machine.

## Ce que ça fait vraiment
Il récupère les données par SMB, rsync ou tar sur ssh, sans logiciel client.
Les fichiers identiques entre postes ne sont stockés qu'une fois, avec compression.
Une interface CGI permet de suivre, lancer et restaurer, et des rappels partent par courriel.

## Comment c'est branché
```mermaid
flowchart TD
  C["conf/config.pl"] --> D["bin/BackupPC"]
  D --> DU["bin/BackupPC_dump"]
  D --> N["bin/BackupPC_nightly"]
  DU --> X["Xfer Rsync, Smb, Tar"]
  DU --> ST["Storage/Text.pm"]
  W["cgi-bin/BackupPC_Admin"] --> B["CGI/Browse.pm"]
  B --> L["Lib.pm"]
```

## Essayer
```bash
tar zxf BackupPC-__VERSION__.tar.gz
cd BackupPC-__VERSION__
perl configure.pl
```

## Coût et pièges
Gratuit, installation en root. Besoin réel : Perl, BackupPC::XS, rsync-bpc et Samba pour Windows. La version 4 n'est pas empaquetée pour toutes les distributions.

## Ce que ce n'est pas
Pas une archive hors site à lui seul : des copies permanentes sur bande sont à prévoir à part. La liste des systèmes testés est ancienne.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À considérer pour sauvegarder quelques serveurs ou postes d'un labo ; pas un outil de versionnage de données ou de modèles.

