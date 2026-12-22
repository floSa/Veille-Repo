---
schema: 1
depot: Automattic/pocket-casts-android
source_readme_sha: 45d53d1a4517d297
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# Automattic/pocket-casts-android

> **Code de l'application Android de podcasts Pocket Casts, pour auditeurs et contributeurs.**

## Le problème
Suivre et synchroniser des podcasts demande un lecteur dédié.
Ce dépôt permet d'en lire et modifier le code.

## Ce que ça fait vraiment
Applications mobile, montre, TV et voiture, découpées en modules Gradle.
Des dépôts de données combinent appels réseau et base locale.
Un module d'intégration avec Tasker est inclus.

## Comment c'est branché
```mermaid
flowchart TD
  app["app/"] --> ply["features/player"]
  auto["automotive/"] --> ply
  ply --> repo["repositories"]
  repo --> srv["servers"]
  repo --> mod["model"]
  bk[".buildkite/"] --> fl["fastlane/"]
```

## Essayer
```bash
./gradlew :app:assembleDebugProd
./gradlew :app:installDebugProd
./gradlew :app:testDebugUnitTest
```

## Coût et pièges
Android Studio pour compiler ; les builds de publication exigent des secrets non fournis.
La tarification de l'application n'est pas détaillée dans le README.

## Ce que ce n'est pas
Ce n'est pas un serveur de podcasts auto-hébergé.
Le dépôt ne contient pas le service en ligne.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : application grand public ; au mieux un exemple d'architecture Android modulaire, hors data / IA.

