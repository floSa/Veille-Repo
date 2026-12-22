---
schema: 1
depot: nats-io/nats.net
source_readme_sha: 543955b57899e245
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# nats-io/nats.net

> **Client .NET officiel de la messagerie distribuée NATS, pour développeurs C#.**

## Le problème
Parler à un serveur NATS depuis .NET demande de gérer protocole, reconnexion et persistance.
L'ancien client `NATS.Client` est appelé à être abandonné.

## Ce que ça fait vraiment
Publication, abonnement et requête-réponse en mode asynchrone, plus JetStream, stockage clé-valeur et objets, services.
La v3 ajoute traces et métriques OpenTelemetry et cible .NET 8 et 10 ainsi que .NET Standard.
Les utilitaires de plus haut niveau vivent à part, dans Orbit.

## Comment c'est branché
```mermaid
flowchart TD
  CORE["NATS.Client.Core"] --> JS["NATS.Client.JetStream"]
  JS --> KV["NATS.Client.KeyValueStore"]
  JS --> OBJ["NATS.Client.ObjectStore"]
  CORE --> SVC["NATS.Client.Services"]
  EX["examples"] --> CORE
  TST["tests"] --> CORE
```

## Essayer
```bash
docker run -p 4222:4222 nats
dotnet new console -n Sub && cd Sub && dotnet add package NATS.Net
```

## Coût et pièges
Gratuit ; il faut un serveur NATS.
Le paquet NuGet est `NATS.Net`, à ne pas confondre avec `NATS.Client` ; .NET 6 n'est plus pris en charge.

## Ce que ce n'est pas
Pas le serveur NATS.
Pas utile hors de l'écosystème .NET.

## Alternatives
nats-io/orbit.net : complément avec des abstractions de plus haut niveau, au-dessus de ce client.

## Pour toi
À ignorer sauf service en C# : en data et IA Python, le client Python de NATS est le bon point d'entrée.

