---
schema: 1
depot: getsentry/sentry-dart
source_readme_sha: 2d62c2b92494efaa
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers, compte à créer]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# getsentry/sentry-dart

> **SDK Sentry pour Dart et Flutter**, pour remonter erreurs et performances d'une application.

## Le problème
Les plantages chez les utilisateurs restent invisibles sans collecte centralisée.

## Ce que ça fait vraiment
Un cœur Dart et des paquets d'intégration : Flutter, journalisation, Dio, fichiers, sqflite, drift, Hive, Isar.
Le monorepo est orchestré par Melos, avec des tests de version minimale et de bout en bout.
Les versions sortent en canaux Pre-release, Latest et Stable.

## Comment c'est branché
```mermaid
flowchart TD
  melos["melos.yaml"] --> dart["packages/dart"]
  dart --> flutter["packages/flutter"]
  dart --> dio["packages/dio"]
  dart --> hive["packages/hive"]
  dart --> e2e["e2e_test"]
  flutter --> mintest["min_version_test"]
```

## Essayer
Le README renvoie aux README de chaque paquet. La seule commande citée :
```bash
flutter pub upgrade
```

## Coût et pièges
Les données partent vers Sentry, dont l'offre est payante au-delà d'un quota.
Ajoute environ 1 à 1,5 Mo au binaire. Sur iOS, prendre au moins la version 7.17.0 pour le manifeste de confidentialité.

## Ce que ce n'est pas
Ce n'est pas le serveur Sentry.
Ce n'est pas utile hors d'une application Dart ou Flutter.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu publies du Flutter, car tes besoins d'observabilité en Python passent par un autre SDK.

