---
schema: 1
depot: topjohnwu/Magisk
source_readme_sha: 56761aac74df9567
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

# topjohnwu/Magisk

> **Une suite pour obtenir l'accès root et personnaliser Android, à partir d'Android 7.**

## Le problème
Android interdit l'accès root et la modification des partitions système.
Modifier directement ces partitions est risqué et difficile à annuler.

## Ce que ça fait vraiment
MagiskSU donne le root aux applications autorisées, selon des règles conservées dans une base.
Les modules modifient les partitions en lecture seule.
MagiskBoot déballe et reconstruit les images de démarrage, et Zygisk exécute du code dans les processus des applications.

## Comment c'est branché
```mermaid
flowchart TD
  UI["MainActivity.kt"] --> DL["DownloadEngine.kt"]
  UI --> FLASH["FlashZip.kt"]
  FLASH --> BOOT["boot/lib.rs"]
  APPS["Applications"] --> SU["su/mod.rs"]
  SU --> DB["MagiskDB.kt"]
  DAEMON["daemon.rs"] --> SU
```

## Essayer
Aucune commande documentée : le README renvoie vers ses instructions d'installation et les téléchargements GitHub, seule source officielle.

## Coût et pièges
Gratuit, mais il faut modifier l'image de démarrage de l'appareil, avec un risque de blocage et de perte de garantie.
Seuls les rapports de bogues issus de builds de débogage sont acceptés.

## Ce que ce n'est pas
Ce n'est pas une application ordinaire du magasin : elle change le niveau de sécurité du téléphone.
Certaines applications bancaires ou d'entreprise peuvent refuser un appareil rooté.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : personnalisation de téléphone, sans rapport avec la data ou le MLOps, avec un risque de sécurité sur un appareil professionnel.

