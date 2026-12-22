---
schema: 1
depot: App-vNext/Polly
source_readme_sha: b8683774ca2a36be
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: fondation
alertes: [licence à clauses commerciales]
verdict: ignorer
---

# App-vNext/Polly

> **Résilience pour .NET** : réessais, disjoncteur, délais et limitation de débit.

## Le problème
Les appels réseau échouent par moments et peuvent bloquer toute l'application.

## Ce que ça fait vraiment
On compose un pipeline de stratégies (réessai, disjoncteur, repli, requêtes doublées, délai, limiteur) puis on y exécute son code.
Intégration à l'injection de dépendances et télémétrie via `Polly.Extensions`.
Injection de pannes incluse.

## Comment c'est branché
```mermaid
flowchart TD
  CORE["Polly.Core"] --> EXT["Polly.Extensions"]
  CORE --> RL["Polly.RateLimiting"]
  CORE --> LEG["Polly ancienne API"]
  T["Polly.Core.Tests"] --> CORE
  SM["samples"] --> CORE
```

## Essayer
```sh
dotnet add package Polly.Core
dotnet add package Polly.Extensions
```

## Coût et pièges
Projet .NET. Frais de 20 USD par mois demandés aux entreprises tirant au moins 20 000 USD d'un produit qui référence directement la prochaine version majeure.

## Ce que ce n'est pas
Pas une bibliothèque Python.
Le délai suppose un code qui respecte l'annulation.

## Alternatives
Microsoft.Extensions.Resilience : s'appuie sur Polly, sans les frais.

## Pour toi
À ignorer : réservé à .NET, même si les motifs de résilience valent pour tes appels LLM.

