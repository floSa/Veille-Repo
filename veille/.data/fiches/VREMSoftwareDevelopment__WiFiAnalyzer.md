---
schema: 1
depot: VREMSoftwareDevelopment/WiFiAnalyzer
source_readme_sha: 29690a1af0ed689e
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

# VREMSoftwareDevelopment/WiFiAnalyzer

> **Application Android** qui analyse les réseaux Wi-Fi proches pour choisir un canal.

## Le problème
Un Wi-Fi lent vient souvent d'un canal encombré, invisible sans outil.

## Ce que ça fait vraiment
Liste les points d'accès et trace la puissance du signal par canal et dans le temps.
Note les canaux sur 2,4, 5 et 6 GHz selon le matériel.
Estime la distance, filtre et exporte les détails.
N'utilise pas internet et annonce ne rien collecter.

## Comment c'est branché
```mermaid
flowchart TD
  ROOT["build.gradle.kts"] --> APP["app/build.gradle.kts"]
  LIBS["libs.versions.toml"] --> APP
  APP --> SRC["app/src"]
  LIC["check-license-headers.sh"] --> SRC
  SRC --> FAST["fastlane/metadata"]
  MAN["USER_MANUAL.md"] --> SRC
```

## Essayer
```bash
./gradlew testDebugUnitTest
./gradlew lintDebug
```
Le build se fait en important le projet dans Android Studio.

## Coût et pièges
Gratuit. Android limite la fréquence des analyses Wi-Fi et demande la localisation. Les bandes larges dépendent du matériel.

## Ce que ce n'est pas
Ce n'est pas un outil de cassage de mot de passe ni d'hameçonnage, le README le précise. Ce n'est pas disponible sur iOS.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour le métier : utile seulement pour dépanner un réseau domestique.

