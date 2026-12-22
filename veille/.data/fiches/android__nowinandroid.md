---
schema: 1
depot: android/nowinandroid
source_readme_sha: d6eeade4c74e4cb5
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# android/nowinandroid

> **Application Android de référence** en Kotlin et Compose, pour apprendre l'architecture recommandée.

## Le problème
Il manque souvent un exemple réel et modulaire montrant les bonnes pratiques Android ensemble.

## Ce que ça fait vraiment
Elle affiche les actualités Android, permet de suivre des sujets, mettre en favori, chercher.
Données locales d'abord (Room, DataStore), synchronisation par WorkManager, injection Hilt.
Tests avec doubles au lieu de mocks, captures d'écran et profils de démarrage.

## Comment c'est branché
```mermaid
flowchart TD
  M["MainActivity.kt"] --> N["Navigator.kt"]
  N --> F["modules feature"]
  F --> D["core/domain"]
  D --> R["repositories offline-first"]
  R --> DB["NiaDatabase.kt"]
  R --> Net["NiaNetworkDataSource.kt"]
  Sy["SyncWorker.kt"] --> R
```

## Essayer
```bash
./gradlew assembleRelease -PenableComposeCompilerMetrics=true -PenableComposeCompilerReports=true
```
Pour lancer l'app, importer dans Android Studio et utiliser la variante `demoDebug`.

## Coût et pièges
Android Studio stable requis. Le backend de la variante `prod` n'est pas public.

## Ce que ce n'est pas
Pas un modèle à publier tel quel : travail en cours.
Ne pas lancer `./gradlew test` sur toutes les variantes.

## Alternatives
non documenté

## Pour toi
À ignorer : référence Android, sans lien avec la data ou l'IA.

