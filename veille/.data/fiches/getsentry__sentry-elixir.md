---
schema: 1
depot: getsentry/sentry-elixir
source_readme_sha: b7a0b49a4e994f6c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# getsentry/sentry-elixir

> **SDK Elixir officiel** pour envoyer erreurs, logs et traces à Sentry.

## Le problème
Les plantages d'une application Elixir passent inaperçus dans les journaux.
Sans contexte, les diagnostiquer prend du temps.

## Ce que ça fait vraiment
Il capture exceptions et messages, automatiquement via un handler `:logger` ou à la main.
Il envoie aussi des logs structurés, des transactions OpenTelemetry, des métriques et des check-ins de tâches.
Des intégrations couvrent Phoenix, Plug, Oban et Quantum.

## Comment c'est branché
```mermaid
flowchart TD
  APP["Application Elixir"] --> API["sentry.ex"]
  LH["logger_handler.ex"] --> API
  PC["plug_capture.ex"] --> API
  API --> CL["client.ex"]
  CL --> TP["telemetry_processor"]
  TP --> SD["transport/sender.ex"]
  SD --> HC["http_client.ex"]
```

## Essayer
```bash
MIX_ENV=dev mix sentry.send_test_event
```

## Coût et pièges
Un DSN d'un compte Sentry est nécessaire ; le tarif n'est pas dans le README.
Le README décrit la branche `master`, avec des fonctions pas encore publiées.

## Ce que ce n'est pas
Ce n'est pas la plateforme Sentry, seulement le client.
Aucun client JSON ou HTTP n'est installé automatiquement.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller seulement si tu exploites des services Elixir : sinon prends le SDK Sentry de ton langage.

