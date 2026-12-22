---
schema: 1
depot: jasontaylordev/CleanArchitecture
source_readme_sha: f8fa3e4269d078c9
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# jasontaylordev/CleanArchitecture

> **Gabarit de solution** ASP.NET Core en Clean Architecture, pour développeurs .NET d'entreprise.

## Le problème
Démarrer une application .NET demande de décider couches, accès aux données, identité et tests. Ces choix sont souvent refaits de façon incohérente.

## Ce que ça fait vraiment
Génère une application de tâches avec front Angular, React ou API seule. Les endpoints dispatchent commandes et requêtes, EF Core persiste tâches et identité, sur SQLite, PostgreSQL ou SQL Server. Aspire orchestre le lancement.

## Comment c'est branché
```mermaid
flowchart TD
  U["Utilisateur"] --> C["Client Angular ou React"]
  C --> API["TodoLists.cs"]
  API --> CMD["Commandes"]
  API --> Q["GetTodos.cs"]
  CMD --> D["TodoItem.cs"]
  D --> DB["ApplicationDbContext.cs"]
  ID["IdentityService.cs"] --> DB
```

## Essayer
```bash
dotnet new install Clean.Architecture.Solution.Template
dotnet new ca-sln -cf none -db sqlite -o YourProjectName
dotnet run --project .\src\AppHost
```

## Coût et pièges
Gratuit. Il faut le SDK .NET 10, Node pour les fronts, et Docker ou Podman pour PostgreSQL ou SQL Server.

## Ce que ce n'est pas
Pas un framework ni une application prête à l'emploi : c'est un point de départ à adapter. Ses couches ajoutent de la cérémonie sur un petit projet.

## Alternatives
Non documenté.

## Pour toi
À ignorer hors contexte .NET, car un profil IA et MLOps travaille surtout en Python.

