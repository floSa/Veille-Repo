---
schema: 1
depot: kiwix/kiwix-android
source_readme_sha: d1a081a31d55b6c5
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# kiwix/kiwix-android

> **Lecteur Android hors ligne** d'archives ZIM, pour consulter Wikipédia sans réseau.

## Le problème
Sans connexion, ou avec une connexion chère, les encyclopédies en ligne sont inaccessibles.

## Ce que ça fait vraiment
Lit des archives ZIM, format ouvert très compressé, via Libkiwix. Télécharge des fichiers, exporte les signets. Deux variantes : Play Store, limitée aux dossiers réservés de l'application, et complète, qui lit partout.

## Comment c'est branché
```mermaid
flowchart TD
  SRC["buildSrc/"] --> CORE["core/src/"]
  CORE --> APP["app/src/"]
  APP --> STD["standalonemodule/"]
  APP --> PLAY["playstoremodule/"]
  APP --> BRD["branded/src/"]
  BEN["benchmark/"] --> APP
```

## Essayer
```bash
./gradlew build
```
Après clonage et import dans Android Studio.

## Coût et pièges
Gratuit, Android 7.1 à 15. La variante Play Store supprime vos ZIM à la désinstallation s'ils sont dans ses dossiers. La compilation demande un JDK Java 21.

## Ce que ce n'est pas
Pas un navigateur web ni un outil de création d'archives ZIM. La variante Play Store n'ouvre pas un ZIM placé n'importe où dans le stockage.

## Alternatives
- kiwix-android-branded : dépôt des applications à marque, pour une distribution dédiée.

## Pour toi
Ignorer comme outil de développement : lecteur grand public, utile seulement pour consulter de la documentation hors ligne.

