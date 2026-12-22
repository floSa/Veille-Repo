---
schema: 1
depot: solkin/appteka-android
source_readme_sha: 5035b7d0da20fde3
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# solkin/appteka-android

> **Magasin d'applications Android alternatif** pour découvrir, télécharger et publier des APK.

## Le problème
Distribuer ou trouver un APK hors des magasins officiels oblige à passer par des fichiers échangés sans catalogue ni avis.

## Ce que ça fait vraiment
Parcourir et télécharger des applications, en publier, extraire l'APK d'une application installée.
Profils, notes, avis, favoris et discussion en temps réel.
Kotlin en MVP avec Dagger 2, RxJava 3, Retrofit et OkHttp.

## Comment c'est branché
```mermaid
flowchart TD
  BG["app/build.gradle"] --> SRC["app/src Kotlin MVP"]
  PG["app/proguard-project.txt"] --> BG
  SRC --> KROP["krop/src recadrage"]
  QA["qa/bdui tests"] --> SRC
  FL["fastlane/metadata"] --> BG
```

## Essayer
```bash
git clone https://github.com/solkin/appteka-android.git
cd appteka-android
./gradlew assembleDebug
```

## Coût et pièges
Gratuit. La compilation demande Android Studio, JDK 17 et le SDK API 37.
Les APK sont publiés par les utilisateurs : un antivirus les analyse, l'équipe décline toute responsabilité.

## Ce que ce n'est pas
Ce n'est pas un magasin officiel ni un catalogue vérifié à la main.
Le code publié est le client ; le README ne décrit pas le serveur.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer pour un profil data ou IA, car c'est un magasin d'applications mobiles grand public sans volet données.

