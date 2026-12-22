---
schema: 1
depot: dotnet/macios
source_readme_sha: bb19ba3de2946265
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# dotnet/macios

> **SDK .NET pour créer en C# des applications natives sur les plateformes Apple.**

## Le problème
Écrire du natif Apple impose Objective-C ou Swift.
Les équipes .NET veulent rester en C#.

## Ce que ça fait vraiment
Il expose les API Apple en C#, avec des liaisons en partie générées.
Il fournit le runtime natif, les tâches MSBuild et l'éditeur de liens.
Il couvre iOS, Mac Catalyst, macOS et tvOS, seul ou avec .NET MAUI.

## Comment c'est branché
```mermaid
flowchart TD
  rgen["src/rgen"] --> src["src (Foundation, UIKit)"]
  src --> rt["runtime"]
  dn["dotnet"] --> ms["msbuild"]
  ms --> tools["tools"]
  tools --> rt
  tests["tests"] --> src
```

## Essayer
```bash
dotnet workload install ios macos tvos maccatalyst
```

## Coût et pièges
Gratuit ; le CLI .NET est requis, les autres prérequis ne sont pas détaillés dans le README.
La licence n'a pas été identifiée par GitHub.

## Ce que ce n'est pas
Ce n'est pas un cadre d'interface multiplateforme : c'est le rôle de .NET MAUI.
Les anciens Xamarin.iOS et Mac sont abandonnés.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour un profil data / IA : outillage de développement applicatif Apple en C#, hors de ton périmètre.

