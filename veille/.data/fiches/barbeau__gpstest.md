---
schema: 1
depot: barbeau/gpstest
source_readme_sha: 3bbe636db96e0643
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# barbeau/gpstest

> **Application Android** de test des signaux satellites GNSS, pour développeurs et curieux de géolocalisation.

## Le problème
Savoir ce que capte réellement le récepteur d'un téléphone, et avec quelle précision, n'est pas évident.

## Ce que ça fait vraiment
Affiche les satellites GPS, GLONASS, BeiDou, Galileo, QZSS, IRNSS et SBAS, avec double fréquence si le matériel le permet.
Permet de journaliser les données GNSS pour analyse.
Une application montre accompagne celle du téléphone.

## Comment c'est branché
```mermaid
flowchart TD
  BG["build.gradle"] --> LIB["library/src"]
  APP["GPSTest/src"] --> LIB
  WEAR["wear/src"] --> LIB
  DATA["device_models_supplement.csv"] --> SCR["database.js"]
  FL["fastlane/metadata"] --> APP
```

## Essayer
Aucune commande documentée ; le README renvoie à une section d'installation et à la compilation avec Android Studio.

## Coût et pièges
Gratuit, Apache-2.0. La double fréquence exige Android 8.0 et un matériel compatible.

## Ce que ce n'est pas
Pas une application de navigation ni de cartographie.
La précision mesurée dépend entièrement du téléphone.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer en général ; à ressortir si tu dois collecter des données GNSS brutes pour un modèle de localisation.

