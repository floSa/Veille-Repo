---
schema: 1
depot: Nandanrmenon/florid
source_readme_sha: 39e3062b3c87b16a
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

# Nandanrmenon/florid

> **Client Android moderne pour parcourir et installer les applications libres de F-Droid.**

## Le problème
Le client F-Droid officiel a une interface jugée datée par certains utilisateurs.
Trouver et mettre à jour des applications libres doit rester simple.

## Ce que ça fait vraiment
Application Flutter en Material 3 avec recherche, catégories, téléchargement, installation et détection des mises à jour.
Elle synchronise le dépôt et le met en cache localement.

## Comment c'est branché
```mermaid
flowchart TD
  API["fdroid_api_service.dart"] --> DBS["database_service.dart"]
  AP["app_provider.dart"] --> API
  HOME["home_screen.dart"] --> AP
  DET["app_details_screen.dart"] --> DP["download_provider.dart"]
  DP --> ANDR["MainActivity.kt"]
  UPD["update_check_service.dart"] --> AP
```

## Essayer
```bash
flutter pub get
flutter run
flutter build apk --split-per-abi
```

## Coût et pièges
Gratuit ; Flutter, Dart 3.9.2 et SDK Android pour compiler.
Le README mentionne une page d'analytics, à examiner avant usage.

## Ce que ce n'est pas
Pas un produit affilié à F-Droid.
Pas un dépôt d'applications, seulement un client.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : confort Android personnel, sans lien avec tes sujets.

