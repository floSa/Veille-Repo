# NuGet/NuGetGallery

> **Code of nuget.org**: the .NET package gallery, its services and its background jobs.

## The problem
A package ecosystem needs a place to publish, search and distribute libraries.

## What it actually does
It contains the gallery's MVC web application, its services and its core.
Executable jobs implement the NuGet V3 API and the operation of the site.
A module indexes for Azure Search, and a Python script analyses statistics logs.

## How it is wired
```mermaid
flowchart TD
  WEB["src/NuGetGallery"] --> SV["src/NuGetGallery.Services"]
  SV --> CORE["src/NuGetGallery.Core"]
  WEB --> FE["src/Bootstrap"]
  J["NuGet.Jobs.sln"] --> AS["src/NuGet.Services.AzureSearch"]
  AS --> CORE
  ST["python/StatsLogParser"] --> J
  T["tests/NuGetGallery.Facts"] --> WEB
```

## Trying it
```bash
git clone https://github.com/NuGet/NuGetGallery.git
.\build.ps1
.\tools\Setup-DevEnvironment.ps1
aspire start
```

## Cost and gotchas
Windows environment with Visual Studio 2022, SQL Server LocalDB, and Azure for a full deployment. Real need: .NET.

## What it is not
Not a lightweight private registry to install: it is the code of the public platform, heavy to operate. Nor is it the NuGet client.

## Alternatives
No alternative repository named in the README.

## For you
Skip unless you work in .NET or study the architecture of a package registry: nothing for data or AI.
