---
schema: 1
depot: PostHog/posthog-ruby
source_readme_sha: 34e595acbb694644
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers, clé d'API]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, dépend d'un SaaS, matière insuffisante]
verdict: ignorer
---

# PostHog/posthog-ruby

> **SDK Ruby** pour envoyer des évènements et évaluer des feature flags PostHog.

## Le problème
Instrumenter une application Ruby à la main demande de gérer lots, envois et drapeaux.

## Ce que ça fait vraiment
Met les messages en lot et les envoie par un worker.
Évalue des feature flags, avec intégration Rails et capture d'exceptions, et un module MCP.

## Comment c'est branché
```mermaid
flowchart TD
  R["posthog-rails railtie.rb"] --> C["client.rb"]
  C --> F["feature_flags.rb"]
  C --> B["message_batch.rb"]
  B --> W["send_worker.rb"]
  W --> T["transport.rb"]
  M["mcp/sink.rb"] --> C
```

## Essayer
Aucune commande documentée : les exemples sont sur la documentation officielle.

## Coût et pièges
Il faut un projet PostHog et sa clé ; la facturation suit le volume d'évènements.

## Ce que ce n'est pas
Pas PostHog lui-même : seulement le client côté serveur Ruby.

## Alternatives
Non documenté.

## Pour toi
À ignorer : utile seulement pour une application Ruby déjà branchée sur PostHog.

