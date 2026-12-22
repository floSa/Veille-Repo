# jasontaylordev/CleanArchitecture

> ASP.NET Core **solution template** in Clean Architecture, for enterprise .NET developers.

## The problem
Starting a .NET application means deciding on layers, data access, identity and tests. These choices are often remade inconsistently.

## What it actually does
Generates a to-do application with an Angular or React front end, or API only. The endpoints dispatch commands and queries, EF Core persists tasks and identity, on SQLite, PostgreSQL or SQL Server. Aspire orchestrates the launch.

## How it is wired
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

## Trying it
```bash
dotnet new install Clean.Architecture.Solution.Template
dotnet new ca-sln -cf none -db sqlite -o YourProjectName
dotnet run --project .\src\AppHost
```

## Cost and gotchas
Free. You need the .NET 10 SDK, Node for the front ends, and Docker or Podman for PostgreSQL or SQL Server.

## What it is not
Not a framework nor a ready-to-use application: it is a starting point to adapt. Its layers add ceremony on a small project.

## Alternatives
Not documented.

## For you
Skip outside a .NET context, since an AI and MLOps profile works mostly in Python.
