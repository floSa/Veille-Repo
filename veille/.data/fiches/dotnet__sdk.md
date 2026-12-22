---
schema: 1
depot: dotnet/sdk
source_readme_sha: 2a993b64dfb6bbd4
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# dotnet/sdk

> **Cœur de la CLI dotnet et des tâches MSBuild pour créer des projets .NET.**

## Le problème
Sans SDK commun, la CLI et Visual Studio construiraient les projets différemment.

## Ce que ça fait vraiment
Il contient la commande dotnet, les tâches MSBuild et les modèles de projets.
Des analyseurs et des contrôles de compatibilité font partie des sources.
Le SDK installé inclut le runtime et les outils.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["src/Cli"] --> TE["src/TemplateEngine"]
  CLI --> TASK["src/Tasks"]
  TE --> FEED["template_feed"]
  TASK --> COMP["src/Compatibility"]
  CLI --> TESTS["test/dotnet.Tests"]
  ENG["eng"] --> CLI
```

## Essayer
```bash
dotnet build
```

## Coût et pièges
Gratuit ; compiler le dépôt suit un guide développeur et le script eng\dogfood.cmd.

## Ce que ce n'est pas
Pas le dépôt des scripts dotnet-install ni le système de projet de Visual Studio.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer comme dépôt : on installe le SDK publié, sans avoir à lire ses sources.

