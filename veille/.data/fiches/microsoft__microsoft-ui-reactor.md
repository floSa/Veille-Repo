---
schema: 1
depot: microsoft/microsoft-ui-reactor
source_readme_sha: d32640edf3d6c1ce
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# microsoft/microsoft-ui-reactor

> **Cadre C# déclaratif à composants et hooks, pour développeurs d'applications de bureau WinUI 3.**

## Le problème
Les développeurs venus de React ou SwiftUI attendent un état placé près du rendu et une composition typée. XAML et MVVM n'offrent pas ce modèle.

## Ce que ça fait vraiment
Un arbre d'éléments virtuel est comparé à chaque rendu, et seuls les vrais contrôles WinUI modifiés sont mis à jour.
L'interface s'écrit en C# pur : hooks (`UseState`, `UseEffect`), fabriques typées, ni `App.xaml` ni ViewModel.
S'ajoutent mise en page flex, graphiques, navigation, grille de données, un CLI `mur` et des analyseurs Roslyn.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["src/Reactor.Cli"] --> RC["src/Reactor - arbre virtuel et reconciler"]
  RA["src/Reactor.Advanced"] --> RC
  AN["src/Reactor.Analyzers"] --> RC
  SM["samples/ReactorGallery et apps"] --> RA
  TS["tests/Reactor.Tests"] --> RC
  DP["tools/Reactor.DocPipeline"] --> DG["docs/guide et docs/specs"]
```

## Essayer
```bash
winget install Microsoft.WinAppCli
winapp new -t reactor -n MyApp
cd MyApp
dotnet run
```

## Coût et pièges
Gratuit, mais Windows, le SDK .NET et le mode développeur sont nécessaires. En compilation depuis les sources, `-p:Platform=x64` est obligatoire et un chemin trop long casse la construction.

## Ce que ce n'est pas
Ce n'est pas une nouvelle plateforme d'interface ni le remplaçant de XAML. L'API est avant 1.0 et peut changer sans préavis. L'extension Visual Studio est la partie la plus fragile.

## Alternatives
- microsoft/windows-rs (windows-reactor) : la même idée en Rust.

## Pour toi
Ignorer, car c'est de l'interface Windows en C#, loin d'un métier data ou MLOps.

