---
schema: 1
depot: getsentry/sentry-java
source_readme_sha: 7c6ca3f99b3701b3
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

# getsentry/sentry-java

> **SDK Sentry** pour remonter erreurs et traces d'applications Java et Android.

## Le problème
Sans remontée d'erreurs, les plantages en production ne sont connus que par les utilisateurs.

## Ce que ça fait vraiment
Capture erreurs et traces et les envoie à Sentry.
Modules Android (relecture de session, navigation, SQLite), intégrations Spring, journalisation et Apollo.
Pont OpenTelemetry et modules distribués sur Maven Central.

## Comment c'est branché
```mermaid
flowchart TD
  AC["sentry-android-core"] --> SEN["sentry/ noyau"]
  REP["sentry-android-replay"] --> AC
  SPR["sentry-spring"] --> SEN
  APO["sentry-apollo-4"] --> SEN
  OTEL["sentry-opentelemetry"] --> SEN
  SMP["sentry-samples"] --> SPR
```

## Essayer
Aucune commande documentée dans le README ; les paquets `io.sentry` sont sur Maven Central.

## Coût et pièges
Il faut un serveur Sentry, sentry.io ou auto-hébergé, avec une version minimale pour ce dernier.
Les données d'erreur, voire de session, quittent l'application : à cadrer côté confidentialité.

## Ce que ce n'est pas
Ce n'est pas le serveur Sentry.
Le SDK Python n'est pas dans ce dépôt.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf si tu as un service Java à surveiller, car il ne couvre pas les pipelines Python.

