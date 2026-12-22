---
schema: 1
depot: getlago/lago-api
source_readme_sha: 56287e4f6619ea17
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft, matière insuffisante]
verdict: surveiller
---

# getlago/lago-api

> **Backend de facturation** à l'usage et par abonnement, alternative open source à Stripe Billing.

## Le problème
Facturer à la consommation oblige à compter des événements et à gérer des grilles de prix complexes. Le développer soi-même est source d'erreurs.

## Ce que ça fait vraiment
Application Rails : les requêtes REST et GraphQL, les messages Kafka et les tâches planifiées appellent des services métier. Les données vont dans Postgres ou ClickHouse, et le travail asynchrone passe par Sidekiq.

## Comment c'est branché
```mermaid
flowchart TD
  rest["config/routes : REST"] --> services["app/services"]
  gql["app/graphql"] --> services
  kafka["karafka.rb"] --> services
  clock["clock.rb"] --> jobs["app/jobs : Sidekiq"]
  services --> jobs
  services --> models["app/models"]
  models --> ch["ClickHouse"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au wiki pour l'environnement de développement.

## Coût et pièges
Licence AGPL-3.0 : un service modifié et exposé doit publier son code. Environnement Ruby avec plusieurs bases et files à exploiter.

## Ce que ce n'est pas
Ce n'est pas un prestataire de paiement, et ce dépôt ne contient que l'API, pas l'ensemble du produit Lago.

## Alternatives
Aucun dépôt alternatif nommé ; le README se positionne seulement face à Stripe Billing.

## Pour toi
À surveiller si tu dois facturer une API d'IA à l'usage, car le comptage d'événements est son cœur.

