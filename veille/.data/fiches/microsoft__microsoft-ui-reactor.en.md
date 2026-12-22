# microsoft/microsoft-ui-reactor

> **Declarative C# framework with components and hooks, for WinUI 3 desktop application developers.**

## The problem
Developers coming from React or SwiftUI expect state placed near the rendering and typed composition. XAML and MVVM do not offer this model.

## What it actually does
A virtual element tree is compared at each render, and only the real WinUI controls that changed are updated.
The interface is written in pure C#: hooks (`UseState`, `UseEffect`), typed factories, no `App.xaml` or ViewModel.
On top come flex layout, charts, navigation, data grid, a `mur` CLI and Roslyn analyzers.

## How it is wired
```mermaid
flowchart TD
  CLI["src/Reactor.Cli"] --> RC["src/Reactor - arbre virtuel et reconciler"]
  RA["src/Reactor.Advanced"] --> RC
  AN["src/Reactor.Analyzers"] --> RC
  SM["samples/ReactorGallery et apps"] --> RA
  TS["tests/Reactor.Tests"] --> RC
  DP["tools/Reactor.DocPipeline"] --> DG["docs/guide et docs/specs"]
```

## Trying it
```bash
winget install Microsoft.WinAppCli
winapp new -t reactor -n MyApp
cd MyApp
dotnet run
```

## Cost and gotchas
Free, but Windows, the .NET SDK and developer mode are required. When building from source, `-p:Platform=x64` is mandatory and a path that is too long breaks the build.

## What it is not
It is not a new UI platform nor the replacement for XAML. The API is pre-1.0 and may change without notice. The Visual Studio extension is the most fragile part.

## Alternatives
- microsoft/windows-rs (windows-reactor): the same idea in Rust.

## For you
Ignore, since it is Windows UI in C#, far from a data or MLOps job.
