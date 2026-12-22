---
schema: 1
depot: androidx/androidx
source_readme_sha: 6060a649a89a0e31
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# androidx/androidx

> **Suite Jetpack** de bibliothèques officielles pour développer des applications Android compatibles entre versions.

## Le problème
Les API de la plateforme Android évoluent avec chaque version du système.
Sans couche découplée, la compatibilité ascendante et le code répétitif pèsent sur le développeur.

## Ce que ça fait vraiment
Regroupe les paquets androidx.* : Compose, Core, Lifecycle, Navigation, Room, WorkManager, AppCompat.
Les bibliothèques sont mises à jour indépendamment de la plateforme.
Les binaires AAR et JAR sont distribués via Google Maven.

## Comment c'est branché
```mermaid
flowchart TD
  V["libraryversions.toml"] --> G["build.gradle"]
  G --> C["core/core/"]
  C --> L["lifecycle/"]
  L --> N["navigation/"]
  CR["compose/runtime/"] --> M["compose/material3/"]
  M --> W["wear/compose/"]
```

## Essayer
Aucune commande documentée dans le README ; il renvoie à la documentation d'onboarding.

## Coût et pièges
Gratuit. Besoin réel : Gradle et l'écosystème Android.
Les contributions via GitHub sont expérimentales et limitées à quelques projets, avec accord de contribution Google.

## Ce que ce n'est pas
Ce n'est pas la plateforme Android elle-même.
Pas un projet à cloner pour l'utiliser : on consomme les artefacts Maven ; aucun nouveau module n'est accepté.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer : utile seulement pour développer des applications Android, hors périmètre data et MLOps.

