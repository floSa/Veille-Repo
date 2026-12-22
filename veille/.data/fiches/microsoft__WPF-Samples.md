---
schema: 1
depot: microsoft/WPF-Samples
source_readme_sha: d06449b1e9db9d20
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# microsoft/WPF-Samples

> **Exemples WPF officiels** illustrant les API Windows en .NET, pour développeurs de bureau.

## Le problème
Comprendre une API WPF à partir de la référence seule est lent sans exemple exécutable.

## Ce que ça fait vraiment
Projets classés par thème (liaison de données, graphismes, animation, styles, documents, interopérabilité, accessibilité), ciblant .NET 10. Des branches couvrent des versions antérieures, dont le .NET Framework 4.7.2.

## Comment c'est branché
```mermaid
flowchart TD
  sln["WPFSamples.sln"] --> gs["Getting Started"]
  sln --> apps["Sample Applications"]
  gs --> db["Data Binding"]
  gs --> styles["Styles et Templates"]
  db --> gfx["Graphics"]
  styles --> anim["Animation"]
```

## Essayer
```bash
git clone https://github.com/microsoft/WPF-Samples
dotnet build
```

## Coût et pièges
Gratuit. Windows, Visual Studio 2026 et SDK .NET 10 requis ; les projets C++ ne compilent pas avec `dotnet build`.

## Ce que ce n'est pas
Pas des applications de référence : certains exemples ignorent les bonnes pratiques d'accessibilité.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : interfaces Windows natives, hors du périmètre data, IA et MLOps.

