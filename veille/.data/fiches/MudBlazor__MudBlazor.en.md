# MudBlazor/MudBlazor

> **Material Design components for Blazor**, for .NET developers who want to avoid CSS and JavaScript.

## The problem
Building a clean Blazor interface otherwise means rewriting your own components and tinkering with CSS and JavaScript.

## What it actually does
Components written in C#, with no dependency on other component libraries, with JavaScript limited to what is necessary.
Internal services handle scrolling, for example, through JS interop.
The repository includes a documentation application and Roslyn analyzers with code fixes.

## How it is wired
```mermaid
flowchart TD
  DEV["Developpeur .NET"] --> COMP["MudBlazor Components"]
  COMP --> SM["ScrollManager.cs"]
  SM --> JS["mudScrollManager.js"]
  COMP --> DOM["DOM navigateur"]
  DEV --> AN["MudBlazor.Analyzers"]
  DOCS["MudBlazor.Docs"] --> COMP
```

## Trying it
No command documented in the README, which points to the installation guide. Usage example:
```bash
# Dans un fichier .razor
<MudButton Variant="Variant.Filled" Color="Color.Primary">Click Me</MudButton>
```

## Cost and gotchas
Free, MIT. You need .NET and a Blazor project.

## What it is not
It is not usable outside Blazor.
The style follows Material Design: departing from it requires CSS.

## Alternatives
No alternative named in the README.

## For you
Skip it: useful only in a .NET ecosystem, while data work mostly goes through Python.
