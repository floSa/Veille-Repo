---
schema: 1
depot: NuGet/NuGetGallery
source_readme_sha: 511bda52c3e3ba61
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# NuGet/NuGetGallery

> **Code de nuget.org** : galerie de paquets .NET, ses services et ses jobs d'arrière-plan.

## Le problème
Un écosystème de paquets a besoin d'un lieu pour publier, chercher et distribuer les bibliothèques.

## Ce que ça fait vraiment
Il contient l'application web MVC de la galerie, ses services et son noyau.
Des jobs exécutables implémentent l'API NuGet V3 et l'exploitation du site.
Un module indexe pour Azure Search, et un script Python analyse les journaux de statistiques.

## Comment c'est branché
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

## Essayer
```bash
git clone https://github.com/NuGet/NuGetGallery.git
.\build.ps1
.\tools\Setup-DevEnvironment.ps1
aspire start
```

## Coût et pièges
Environnement Windows avec Visual Studio 2022, SQL Server LocalDB, et Azure pour un déploiement complet. Besoin réel : .NET.

## Ce que ce n'est pas
Pas un registre privé léger à installer : c'est le code de la plateforme publique, lourd à exploiter. Ce n'est pas non plus le client NuGet.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer sauf si tu travailles en .NET ou étudies l'architecture d'un registre de paquets : rien pour la data ou l'IA.

