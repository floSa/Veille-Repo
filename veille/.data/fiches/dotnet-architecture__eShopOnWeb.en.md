# dotnet-architecture/eShopOnWeb

> **Monolithic ASP.NET Core reference application**, for learning clean architecture in .NET.

## The problem
Without a complete example, architecture principles stay theoretical for a .NET developer.

## What it actually does
A sample shop in ASP.NET Core 8: `ApplicationCore` holds entities and services with no technical dependency, `Infrastructure` implements them with Entity Framework.
`Web`, `PublicApi` and the Blazor admin consume them. Accompanies a free eBook.

## How it is wired
```mermaid
flowchart TD
  WEB["Web/Program.cs"] --> SVC["OrderService.cs"]
  API["PublicApi/Program.cs"] --> SVC
  BLZ["BlazorAdmin"] --> API
  SVC --> ITF["IRepository.cs"]
  REPO["EfRepository.cs"] --> ITF
  REPO --> CTX["CatalogContext.cs"]
```

## Trying it
```bash
docker-compose build
docker-compose up
```

## Cost and gotchas
The `azd up` deployment creates billed Azure resources.
Locally, you need SQL Server or the in-memory database.

## What it is not
It is not a real commerce site: essential features are deliberately missing.
The repository is archived; development continues on dotnet/eShop.

## Alternatives
- dotnet/eShop: the maintained version, the successor.
- NimblePros/eShopOnWeb: community continuation of this application.

## For you
Skip it: archived and .NET-centric; hexagonal principles are better learned from a maintained example.
