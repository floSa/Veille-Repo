---
schema: 1
depot: kgrzybek/modular-monolith-with-ddd
source_readme_sha: f499f28f3736b088
ecrite_le: 2026-12-22
nature: doc
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: surveiller
---

# kgrzybek/modular-monolith-with-ddd

> **Application .NET d'exemple** montrant un monolithe modulaire conçu en DDD.

## Le problème
Les exemples d'architecture sont souvent trop simples pour montrer de vraies décisions.

## Ce que ça fait vraiment
Gère des groupes de rencontre façon Meetup : modules isolés, CQRS, événements entre modules avec boîtes d'envoi et de réception, event sourcing pour les paiements.
SQL Server avec un schéma par module.
Décisions documentées en C4.

## Comment c'est branché
```mermaid
flowchart TD
  API["API Startup.cs"] --> ME["MeetingsModule"]
  API --> PAY["PaymentsModule"]
  ME --> AGG["Meeting.cs"]
  AGG --> SQL[("SQL Server")]
  AGG --> OUT["ProcessOutboxJob"]
  OUT --> BUS["InMemoryEventBus"]
  PAY --> ES[("SQL Stream Store")]
```

## Essayer
Aucune commande reprise ici : le README tronqué n'en fournit pas ; l'architecture mentionne `docker-compose.yml`.

## Coût et pièges
.NET 8, SQL Server et IdentityServer4. Le README pose une condition politique d'usage sur la guerre en Ukraine.

## Ce que ce n'est pas
Pas un produit à déployer : infrastructure et déploiement sont hors champ.
Pas la seule bonne architecture, de son propre aveu.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : lecture utile pour les motifs outbox et inbox dans un pipeline, même si le code est en C#.

