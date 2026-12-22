---
schema: 1
depot: TeamAmaze/AmazeFileManager
source_readme_sha: 44caeccfcc713688
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# TeamAmaze/AmazeFileManager

> **Gestionnaire de fichiers Android** libre, en Material Design, pour utilisateurs avancés.

## Le problème
Le gestionnaire fourni avec un téléphone est souvent limité : pas d'onglets, pas d'accès root, pas d'archives ni de chiffrement.

## Ce que ça fait vraiment
Copie, déplace, supprime, compresse et extrait, sur plusieurs onglets. Gère les applications installées, explore en root, chiffre en AES, lit bases de données, archives, APK et texte. Les services cloud demandent un module additionnel payant. Sans publicité ni achat intégré.

## Comment c'est branché
```mermaid
flowchart TD
  GRA["build.gradle"] --> APP["app/src"]
  LIBS["gradle/libs.versions.toml"] --> GRA
  APP --> FO["file_operations - Rust"]
  APP --> CC["commons_compress_7z"]
  APP --> PS["portscanner"]
  FAST["fastlane/metadata"] --> APP
  TX[".tx/config - traductions"] --> APP
```

## Essayer
Aucune commande documentée dans le README : l'application se télécharge depuis les magasins.

## Coût et pièges
Application gratuite, greffon cloud payant. Sur Android KitKat, les écritures sur carte SD externe peuvent échouer : risque de perte de fichiers. Les APK signés par d'autres cassent les greffons.

## Ce que ce n'est pas
Ce n'est pas un outil de synchronisation ni de sauvegarde. La redistribution préinstallée est permise mais sous GPL v3.

## Alternatives
Aucune nommée ; Amaze File Utilities est une application complémentaire du même éditeur.

## Pour toi
Application grand public sans rapport avec la data ou l'IA, utile au mieux sur ton propre téléphone.

