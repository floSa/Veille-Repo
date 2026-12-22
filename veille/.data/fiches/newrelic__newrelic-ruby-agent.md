---
schema: 1
depot: newrelic/newrelic-ruby-agent
source_readme_sha: d25e2634398b85c3
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# newrelic/newrelic-ruby-agent

> **L'agent New Relic qui surveille les performances des applications Ruby.**

## Le problème
Sans instrumentation, les lenteurs d'une application Ruby en production restent difficiles à localiser.

## Ce que ça fait vraiment
S'installe comme gem ou plugin Rails et instrumente frameworks et bibliothèques.
Se configure par `newrelic.yml`.
Ajoute le traçage via `infinite_tracing`.
Permet aussi de remonter des données métier.

## Comment c'est branché
```mermaid
flowchart TD
  E["lib/newrelic_rpm.rb"] --> A["lib/new_relic/agent.rb"]
  A --> I["lib/new_relic instrumentations"]
  C["newrelic.yml"] --> A
  T["infinite_tracing/lib"] --> A
  MV["test/multiverse"] --> I
```

## Essayer
```bash
gem install newrelic_rpm
```

## Coût et pièges
Demande Ruby et un compte New Relic ; les données partent chez l'éditeur et l'usage peut être facturé.
Nettoyer les journaux de toute donnée personnelle avant de les partager.

## Ce que ce n'est pas
Ce n'est pas un outil d'observabilité autonome, ni un agent pour Python.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, puisque tes services data sont rarement en Ruby.

