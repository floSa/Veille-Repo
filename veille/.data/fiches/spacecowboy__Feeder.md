---
schema: 1
depot: spacecowboy/Feeder
source_readme_sha: 77da714a969d9b7d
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

# spacecowboy/Feeder

> Lecteur de flux RSS local pour Android, sans compte, pour qui suit ses sources.

## Le problème
La plupart des lecteurs de flux exigent un compte ou un service distant.

## Ce que ça fait vraiment
Il lit RSS, Atom et JSONFeed directement sur l'appareil.
Il permet la lecture hors ligne, les notifications et l'import ou export OPML.
Il ne se synchronise pas avec les services habituels.

## Comment c'est branché
```mermaid
flowchart TD
  lib["libs.versions.toml"] --> gr["app/build.gradle.kts"]
  gr --> src["app/src"]
  src --> sch["app/schemas"]
  ci[".circleci/config.yml"] --> rel["release.sh"]
  rel --> fl["fastlane/metadata"]
```

## Essayer
```bash
git clone https://github.com/spacecowboy/Feeder.git
./gradlew installFdroidDebug
```

## Coût et pièges
Gratuit ; disponible sur F-Droid, Google Play et en APK.

## Ce que ce n'est pas
Pas un client de synchronisation RSS.
Pas de version autre qu'Android.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer comme outil de travail : pratique pour ta veille sur téléphone, mais il n'alimente aucun pipeline.

