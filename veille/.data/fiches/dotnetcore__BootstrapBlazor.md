---
schema: 1
depot: dotnetcore/BootstrapBlazor
source_readme_sha: 69eb26d46c1d5ca6
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# dotnetcore/BootstrapBlazor

> **Composants d'interface Blazor** basés sur Bootstrap, pour développeurs .NET d'applications d'entreprise.

## Le problème
Blazor seul oblige à recoder tableaux, formulaires et boutons à chaque application.

## Ce que ça fait vraiment
Fournit des composants Razor avec localisation par fichiers JSON, un site de démonstration, des tests unitaires et un modèle de projet en ligne de commande.

## Comment c'est branché
```mermaid
flowchart TD
  P["Version.props"] --> B["src/BootstrapBlazor"]
  L["localization json"] --> B
  B --> S["src/BootstrapBlazor.Server"]
  U["test/UnitTest"] --> B
  SC["scripts/llms"] --> S
```

## Essayer
```bash
dotnet add package BootstrapBlazor
dotnet new install Bootstrap.Blazor.Templates::*
dotnet new bbapp
```

## Coût et pièges
SDK .NET requis. Il faut déclarer le composant racine, la feuille de style, le script et le service.

## Ce que ce n'est pas
Pas utilisable hors de Blazor. Ce n'est pas un framework applicatif complet.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer sauf si ton interface est en .NET : en Python data, il ne s'intègre pas.

