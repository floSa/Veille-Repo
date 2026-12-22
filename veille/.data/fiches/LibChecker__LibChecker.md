---
schema: 1
depot: LibChecker/LibChecker
source_readme_sha: 7ce6885289bc721f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# LibChecker/LibChecker

> **Une application Android** qui inspecte les bibliothèques et signatures des applications, pour développeurs curieux.

## Le problème
On ignore quels SDK, bibliothèques natives et permissions embarque une application installée.
Lire un APK à la main est long.

## Ce que ça fait vraiment
Analyse applications installées, APK et paquets découpés.
Reconnaît les SDK connus grâce aux règles LibChecker-Rules, et détaille ABI, alignement 16 Ko, signatures et composants.
Permet de prendre des instantanés et de comparer les changements entre versions.
Une interface web analyse aussi les paquets localement dans le navigateur.

## Comment c'est branché
```mermaid
flowchart TD
  set["settings.gradle.kts"] --> app["app : application Android"]
  bl["build-logic"] --> app
  libs["gradle/libs.versions.toml"] --> app
  app --> compat["compat"]
  app --> hidden["hidden-api"]
  bench["macrobenchmark"] --> app
```

## Essayer
Aucune commande dans le README : on télécharge l'application.

## Coût et pièges
Gratuit ; il faut un appareil Android. La détection ne vaut que ce que valent les règles disponibles.

## Ce que ce n'est pas
Ce n'est pas un antivirus ni un audit de sécurité.
Il ne modifie pas les applications inspectées.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : outil d'inspection Android, sans usage pour des données ou des modèles.

