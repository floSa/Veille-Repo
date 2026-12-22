---
schema: 1
depot: zacharee/InstallWithOptions
source_readme_sha: 56a4effdb24f140c
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# zacharee/InstallWithOptions

> **Application Android qui installe des APK avec des options avancées, via Shizuku, sans ADB.**

## Le problème
Installer une app de test, rétrograder un paquet ou contourner un SDK cible trop bas impose ADB et un ordinateur.

## Ce que ça fait vraiment
Elle utilise Shizuku pour obtenir les droits shell et lancer l'installation depuis le téléphone (Android 11 et plus).
Elle gère les APK fractionnés et l'installation groupée de plusieurs apps.
Elle propose des options comme la rétrogradation, l'octroi des permissions d'exécution ou la désactivation de la vérification.

## Comment c'est branché
```mermaid
flowchart TD
  SG["settings.gradle.kts"] --> AB["app/build.gradle.kts"]
  BG["build.gradle.kts"] --> AB
  LV["gradle/libs.versions.toml"] --> AB
  AB --> SRC["app/src"]
  CR["crowdin.yml"] --> SRC
  FL["fastlane/metadata"] --> CH["CHANGELOG.md"]
```

## Essayer
Aucune commande documentée. Le README renvoie au téléchargement depuis GitHub ou IzzyOnDroid.

## Coût et pièges
Gratuit, mais Shizuku est obligatoire ; la version 13.6.0 ne fonctionne pas sur les appareils Mediatek.
Plusieurs erreurs d'installation viennent d'Android lui-même et ne se contournent pas.

## Ce que ce n'est pas
Pas un moyen de passer outre la vérification des signatures. Sur Android 14 et plus, la rétrogradation exige root ou une app en mode test.

## Alternatives
- InstallerX Revived : reprend ces fonctions et en ajoute, si la simplicité ne suffit pas.

## Pour toi
À ignorer côté data et MLOps, car c'est un utilitaire de sideloading Android sans lien avec ces métiers.

