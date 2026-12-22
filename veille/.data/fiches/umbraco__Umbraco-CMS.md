---
schema: 1
depot: umbraco/Umbraco-CMS
source_readme_sha: 6f9b7e47de26eff8
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# umbraco/Umbraco-CMS

> **Système de gestion de contenu** en .NET, pour équipes qui publient des sites.

## Le problème
Faire éditer un site par des non-développeurs demande un outil d'administration dédié.

## Ce que ça fait vraiment
Les éditeurs gèrent le contenu via une interface d'administration et une API de gestion.
Le contenu publié est servi par une API de diffusion, avec aperçu et recherche.
Extensible en .NET.

## Comment c'est branché
```mermaid
flowchart TD
  client["Client d'API"] --> deliv["Api.Delivery Controllers"]
  client --> mgmt["Api.Management Controllers"]
  deliv --> cache["PublishedCache.HybridCache"]
  mgmt --> core["Umbraco.Core Models"]
  mgmt --> search["Infrastructure Search"]
```

## Essayer
```bash
dotnet new install Umbraco.Templates
dotnet new umbraco --name MyProject
cd MyProject
dotnet run
```

## Coût et pièges
MIT et gratuit ; il faut le SDK et le runtime .NET, plus l'hébergement.

## Ce que ce n'est pas
Le README déconseille d'exécuter Umbraco depuis ce code source : installer les modèles puis étendre.
Ce n'est pas un générateur de site statique.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : CMS web .NET, sans lien avec la data ou le MLOps.

