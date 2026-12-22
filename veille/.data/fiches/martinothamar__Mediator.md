---
schema: 1
depot: martinothamar/Mediator
source_readme_sha: f49a6e81b58fa197
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# martinothamar/Mediator

> **Patron médiateur .NET généré à la compilation**, pour développeurs C# soucieux de performance.

## Le problème
Les médiateurs fondés sur la réflexion coûtent au démarrage, supportent mal Native AOT et échouent à l'exécution.

## Ce que ça fait vraiment
Un générateur de source produit l'implémentation de `IMediator` et l'enregistrement DI.
Gère requêtes, commandes, notifications, flux et comportements de pipeline.
Signale à la compilation un handler manquant ; émet métriques et traces au format OpenTelemetry, sur activation.

## Comment c'est branché
```mermaid
flowchart TD
  IG["IncrementalMediatorGenerator.cs"] --> CA["CompilationAnalyzer.cs"]
  CA --> MG["MediatorImplementationGenerator.cs"]
  MG --> TPL["Mediator.sbn-cs"]
  TPL --> IM["IMediator.cs"]
  IM --> PUB["TaskWhenAllPublisher.cs"]
  SMP["samples/apps/ASPNET_Core"] --> IM
```

## Essayer
```bash
dotnet add package Mediator.SourceGenerator --version 3.0.*
dotnet add package Mediator.Abstractions --version 3.0.*
```

## Coût et pièges
SDK .NET requis. Le générateur s'installe dans un seul projet exécutable, sinon erreurs ; les comportements de pipeline s'ajoutent à la main.

## Ce que ce n'est pas
Pas un bus de messages distribué : tout reste dans le processus. L'API ressemble à MediatR sans en être un remplacement garanti.

## Alternatives
- MediatR : la bibliothèque de référence, dont celle-ci reprend l'API.

## Pour toi
À ignorer hors d'un service .NET : l'intérêt est architectural et propre à C#, pas à un flux data ou IA.

