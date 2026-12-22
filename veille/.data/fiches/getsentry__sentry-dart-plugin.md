---
schema: 1
depot: getsentry/sentry-dart-plugin
source_readme_sha: 2607c1be4bbeefe7
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [service tiers]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [matière insuffisante, dépend d'un SaaS]
verdict: ignorer
---

# getsentry/sentry-dart-plugin

> **Plugin de build Dart** qui envoie symboles de débogage et source maps à Sentry.

## Le problème
Sans ces fichiers, les traces de plantage d'une application compilée restent illisibles.

## Ce que ça fait vraiment
Téléverse vers Sentry, via sentry-cli, les symboles Android, iOS/macOS et les source maps Web. La configuration est lue puis les envois sont lancés.

## Comment c'est branché
```mermaid
flowchart TD
  BIN["bin/sentry_dart_plugin.dart"] --> API["lib/sentry_dart_plugin.dart"]
  PUB["pubspec.yaml"] --> CONF["configuration.dart"]
  API --> CONF
  CONF --> VAL["configuration_values.dart"]
  CLI["scripts/update-cli.sh"] --> API
```

## Essayer
Aucune commande documentée dans le README, qui renvoie à la documentation de Sentry.

## Coût et pièges
Un compte Sentry est nécessaire ; les quotas et tarifs ne sont pas documentés dans le dépôt.

## Ce que ce n'est pas
Ce n'est pas le SDK de capture d'erreurs : il ne fait qu'envoyer les artefacts de build.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer hors application Flutter ou Dart suivie dans Sentry : rien d'utile pour des services Python ou des pipelines.

