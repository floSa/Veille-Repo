---
schema: 1
depot: android/camera-samples
source_readme_sha: 6ff2d5f28f56fe41
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# android/camera-samples

> **Catalogue d'exemples** Camera2 et CameraX en Compose, pour développeurs Android.

## Le problème
Les API caméra d'Android sont verbeuses, et chaque fonction demande de la plomberie avant le premier essai.

## Ce que ça fait vraiment
Une application unique liste des exemples par catégorie : photo, vidéo, ML Kit, extensions, réglages manuels.
Chaque exemple est un module Gradle autonome qui réutilise `core-camera`, `core-ui` et `core-theme`.
La tâche `createSample` génère le squelette d'un nouvel exemple.

## Comment c'est branché
```mermaid
flowchart TD
  app["app SampleCatalog.kt"] --> s1["camera2-takeaphoto"]
  app --> s2["camerax-ultrahdr"]
  s1 --> ui["core-ui CameraSampleScaffold"]
  s2 --> ui
  ui --> cam["core-camera"]
  ui --> theme["core-theme"]
```

## Essayer
Le README demande de cloner le dépôt puis de lancer la configuration `app` dans Android Studio.
```bash
./gradlew createSample -PsampleName="camera2-flash" -PscreenName="Camera2FlashScreen" -Ptitle="Camera2 • Flash" -Pdesc="Toggle the flash with Camera2" -Ptype="camera2"
./gradlew spotlessApply
```

## Coût et pièges
Android Studio récent ; un appareil physique pour les extensions, le ralenti et le ML. Aucun Firebase requis.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque à intégrer, mais du code de démonstration.
Le catalogue ne déclare aucune licence détectée : vérifier les en-têtes avant de copier.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf projet de vision embarquée sur Android, où les exemples d'`ImageAnalysis` avec ML Kit feraient gagner du temps.

