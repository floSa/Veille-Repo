---
schema: 1
depot: HydeYYHH/Litube
source_readme_sha: 4794a630346a8056
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# HydeYYHH/Litube

> **Client YouTube** non officiel pour Android, sans publicité et avec téléchargement.

## Le problème
L'application officielle impose des publicités et limite lecture en arrière-plan et hors ligne.

## Ce que ça fait vraiment
Navigue dans le fil, la recherche, les chaînes et les Shorts en écrans Compose natifs.
Lit en arrière-plan, télécharge vidéos, sous-titres et playlists, gère plusieurs comptes.
S'appuie sur un fork de MediaServiceCore, avec SponsorBlock et DeArrow.

## Comment c'est branché
```mermaid
flowchart TD
  S["settings.gradle.kts"] --> B["app/build.gradle.kts"]
  V["libs.versions.toml"] --> B
  B --> A["app/src Compose"]
  P["proguard-rules.pro"] --> A
  F["fastlane/metadata"] --> A
```

## Essayer
```sh
git clone --branch v4 https://github.com/HydeYYHH/litube.git
cd litube
./gradlew :app:assembleDebug
```

## Coût et pièges
Android 7.0 minimum, JDK 21 pour compiler. Un client non officiel peut enfreindre les conditions de YouTube ; prudence avec un compte connecté.

## Ce que ce n'est pas
Pas affilié à Google. L'extraction des flux peut casser quand YouTube change.

## Alternatives
- SmartTube : utilise le même moteur d'origine.
- NewTube : source d'inspiration.

## Pour toi
Ignorer : usage de loisir avec risque sur le compte, sans valeur métier.

