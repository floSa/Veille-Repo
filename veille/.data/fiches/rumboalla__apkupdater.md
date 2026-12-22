---
schema: 1
depot: rumboalla/apkupdater
source_readme_sha: b6d8b8e24870d9a6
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

# rumboalla/apkupdater

> Application Android qui cherche les mises à jour des applis installées dans plusieurs sources.

## Le problème
Les applications installées hors Play Store ne se mettent pas à jour seules.

## Ce que ça fait vraiment
Interroge APKMirror, Aptoide, F-Droid, IzzyOnDroid, APKPure, GitLab, GitHub et Google Play.
Vérifications planifiées avec notification, installation directe ou en root.
Sans publicité ni pistage selon le README.

## Comment c'est branché
```mermaid
flowchart TD
  sk["settings.gradle.kts"] --> ab["app/build.gradle.kts"]
  bk["build.gradle.kts"] --> ab
  ab --> as["app/src"]
  ab --> pr["proguard-rules.pro"]
  as --> fl["fastlane/metadata"]
```

## Essayer
Aucune commande documentée : installer la release stable.

## Coût et pièges
Gratuit, GPL-3.0. Android 5 à 14 ; la confiance dans chaque APK dépend de la source.

## Ce que ce n'est pas
Pas un magasin d'applications.
Ne garantit pas l'authenticité des APK d'agrégateurs tiers.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : confort mobile personnel, sans lien avec la data.

