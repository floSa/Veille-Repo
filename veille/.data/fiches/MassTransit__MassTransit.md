---
schema: 1
depot: MassTransit/MassTransit
source_readme_sha: 093403afbcd4c182
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# MassTransit/MassTransit

> **Framework .NET de messagerie asynchrone pour applications et services faiblement couplés.**

## Le problème
Écrire à la main le routage, les reprises et les sagas au-dessus d'un courtier de messages est répétitif.

## Ce que ça fait vraiment
Définit un bus et un pipeline de messages au-dessus de contrats abstraits.
Branche des transports (RabbitMQ, Azure Service Bus, SQS, SQL, Kafka) et la persistance des sagas.
Fournit un harnais de test et des intégrations de planification.

## Comment c'est branché
```mermaid
flowchart TD
  B["src/MassTransit"] --> A["MassTransit.Abstractions"]
  C["src/Transports"] --> B
  D["src/Persistence"] --> B
  E["MassTransit.TestFramework"] --> B
  F["MassTransit.Tests"] --> E
```

## Essayer
```bash
git clone https://github.com/MassTransit/MassTransit.git
dotnet build
```

## Coût et pièges
Apache-2.0 pour ce dépôt. Il faut le SDK .NET 9 pour compiler et un courtier de messages à exploiter.
Les issues sont réservées aux bugs avérés.

## Ce que ce n'est pas
Pas un courtier de messages : il s'appuie sur ceux cités plus haut.
Pas utilisable hors .NET.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer en data ou MLOps Python : pertinent seulement si tes modèles sont servis dans une architecture .NET.

