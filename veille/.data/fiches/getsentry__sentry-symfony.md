---
schema: 1
depot: getsentry/sentry-symfony
source_readme_sha: d42bf46bb3e0258d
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

# getsentry/sentry-symfony

> **SDK officiel Sentry** pour applications PHP Symfony, qui remonte erreurs et traces.

## Le problème
Les erreurs de production se perdent dans les journaux, sans contexte ni regroupement.

## Ce que ça fait vraiment
Bundle qui enregistre des écouteurs d'erreurs, requêtes, commandes et messages, des décorateurs de tracing pour base de données, HTTP et cache, et des handlers Monolog.

## Comment c'est branché
```mermaid
flowchart TD
  SB["SentryBundle.php"] --> SX["SentryExtension.php"]
  SX --> SV["services.yaml"]
  SV --> ER["ErrorListener.php"]
  SV --> RL["RequestListener.php"]
  SX --> DB["TracingDriverMiddleware.php"]
  ER --> LH["LogsHandler.php"]
```

## Essayer
```bash
composer require sentry/sentry-symfony
```

## Coût et pièges
SDK sous MIT ; il faut un DSN d'une instance Sentry, dont les offres hébergées sont payantes au-delà d'un palier. Besoin de PHP et Composer.

## Ce que ce n'est pas
Ce n'est pas le serveur Sentry ni un outil de supervision de modèles.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf application Symfony : en data, prenez le SDK Sentry Python.

