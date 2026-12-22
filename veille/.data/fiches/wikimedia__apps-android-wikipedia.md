---
schema: 1
depot: wikimedia/apps-android-wikipedia
source_readme_sha: cda02dae4f4148d7
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [matière insuffisante]
verdict: ignorer
---

# wikimedia/apps-android-wikipedia

> **Code source** de l'application Wikipedia officielle pour Android, destiné aux contributeurs.

## Le problème
Consulter Wikipedia confortablement sur mobile demande une application dédiée.

## Ce que ça fait vraiment
L'essentiel du code est dans `app/src`, avec les schémas de base dans `app/schemas`.
Gradle configure le build et `baselineprofile` optimise le démarrage.
fastlane et des scripts Python publient l'application et ses métadonnées.
La documentation est sur le wiki, les tickets sur Phabricator.

## Comment c'est branché
```mermaid
flowchart TD
  root["build.gradle.kts"] --> appg["app/build.gradle"]
  appg --> src["app/src"]
  src --> schemas["app/schemas"]
  base["baselineprofile"] --> src
  py["upload-all.py"] --> fast["fastlane/metadata"]
```

## Essayer
```bash
# Aucune commande documentée dans le README.
```

## Coût et pièges
Gratuit, Apache-2.0. Il faut l'outillage Android pour compiler.
Le README ne décrit pas l'installation : voir le wiki.

## Ce que ce n'est pas
Pas une bibliothèque ni une API d'accès au contenu de Wikipedia.
Pas un dépôt de données pour l'entraînement.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : un exemple d'application Android bien établie, mais rien à en tirer pour la data ou l'IA.

