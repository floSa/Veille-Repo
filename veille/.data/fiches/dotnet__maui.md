---
schema: 1
depot: dotnet/maui
source_readme_sha: 892e385d18504881
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# dotnet/maui

> **Framework C# et XAML** pour créer des applications mobiles et bureau depuis une base unique.

## Le problème
Maintenir une application séparée pour Android, iOS, macOS et Windows multiplie le travail.

## Ce que ça fait vraiment
On définit fenêtres et contrôles partagés, que des handlers propres à chaque plateforme traduisent en interface native.
Il inclut graphismes, services d'appareil et hébergement de Blazor dans une WebView.
C'est le successeur de Xamarin.Forms, étendu au bureau.

## Comment c'est branché
```mermaid
flowchart TD
  D["développeur"] --> W["Window.cs"]
  W --> V["View.cs"]
  V --> B["BindableObject.cs"]
  V --> I["IView.cs"]
  V --> H["Handlers de plateforme"]
  H --> N["interface native"]
  D --> Bl["BlazorWebView.cs"]
```

## Essayer
```bash
dotnet workload install maui
dotnet new maui -n NewApp
```

## Coût et pièges
Gratuit sous MIT. SDK .NET et workload MAUI requis, plus les outils de chaque plateforme.
Plus de 1 400 tickets ouverts.

## Ce que ce n'est pas
Pas de cible Linux ni web native d'après le README.
Pas une bibliothèque Python ni un outil d'analyse de données.

## Alternatives
non documenté

## Pour toi
À ignorer : développement d'applications C#, sans rapport avec la data ou le MLOps.

