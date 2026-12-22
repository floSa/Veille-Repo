---
schema: 1
depot: jellyfin/jellyfin-android
source_readme_sha: 29d7eebbb809505e
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# jellyfin/jellyfin-android

> **Application Android officielle pour se connecter à un serveur multimédia Jellyfin.**

## Le problème
Accéder à son serveur multimédia depuis un navigateur mobile reste peu pratique.
Il manque une intégration native à Android.

## Ce que ça fait vraiment
L'application enveloppe le client web officiel dans une coque native en Kotlin.
Deux variantes : propriétaire avec Chromecast, libre sans.
Elle est distribuée sur Google Play, Amazon et F-Droid.

## Comment c'est branché
```mermaid
flowchart TD
  set["settings.gradle.kts"] --> root["build.gradle.kts"]
  src["buildSrc/src"] --> root
  root --> mod["app/build.gradle.kts"]
  mod --> app["app/src"]
  schema["app/schemas"] --> app
  app --> meta["fastlane/metadata"]
```

## Essayer
```bash
git clone https://github.com/jellyfin/jellyfin-android.git
cd jellyfin-android
./gradlew assembleDebug
./gradlew installDebug
```

## Coût et pièges
Il faut un serveur Jellyfin existant, et le SDK Android pour compiler.
235 issues ouvertes.

## Ce que ce n'est pas
Ce n'est pas le serveur Jellyfin.
Ce n'est pas une interface entièrement native.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : utile seulement si tu héberges Jellyfin chez toi, sans apport pour un profil data / IA.

