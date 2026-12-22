---
schema: 1
depot: JasperFx/wolverine
source_readme_sha: 43ddf559542dbc4c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# JasperFx/wolverine

> **Médiateur et bus de messages** .NET, pour développeurs d'applications serveur.

## Le problème
Relier commandes internes et messages entre services demande beaucoup de code de plomberie.

## Ce que ça fait vraiment
Traite des commandes dans le processus et des messages à travers des transports (RabbitMQ, Kafka, Azure Service Bus, SQS, MQTT, Pulsar).
Persistance durable avec Marten, PostgreSQL, RavenDB ou SQL Server, et sagas.
La version 6.x est la ligne active ; la 5.x ne reçoit que des corrections.

## Comment c'est branché
```mermaid
flowchart TD
  EP["Messaging Endpoints"] --> MED["Mediation Core"]
  MED --> PIPE["Pipeline et Middleware"]
  PIPE --> TR["Transports"]
  PIPE --> DUR["Durability et Sagas"]
  DUR --> DB["SQL Server, Postgresql"]
  CG["Codegen"] --> MED
```

## Essayer
```bash
dotnet build wolverine.slnx -c Release -f net9.0
docker compose up -d
```

## Coût et pièges
Gratuit, MIT, sponsoring proposé. SDK .NET requis ; Docker pour les tests d'intégration.
Lire le guide de migration depuis la 5.x.

## Ce que ce n'est pas
Pas un broker de messages : il s'appuie sur des transports externes.
Pas utilisable hors de .NET.

## Alternatives
Aucune nommée dans le README ; FubuMVC n'est cité que comme prédécesseur.

## Pour toi
À ignorer si ta pile est Python ; pertinent seulement dans une équipe .NET.

