---
schema: 1
depot: mono/SkiaSharp
source_readme_sha: 467dbfff650262fc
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

# mono/SkiaSharp

> **Liaisons .NET de Skia** pour dessiner en 2D sur mobile, serveur et bureau.

## Le problème
Le code .NET n'a pas d'API graphique 2D commune à toutes les plateformes.

## Ce que ça fait vraiment
Expose Skia en C# sur Android, iOS, macOS, Windows, Linux et WebAssembly, avec des vues MAUI et WinUI et l'intégration HarfBuzz. Les bibliothèques natives sont compilées par plateforme et un générateur produit les liaisons.

## Comment c'est branché
```mermaid
flowchart TD
  cake["build.cake"] --> nat["native/"]
  gen["utils/SkiaSharpGenerator"] --> bind["binding/SkiaSharp"]
  nat --> bind
  bind --> views["source/SkiaSharp.Views"]
  views --> maui["source/SkiaSharp.Views.Maui"]
  hb["binding/HarfBuzzSharp"] --> shp["source/SkiaSharp.HarfBuzz"]
```

## Essayer
```bash
nuget install SkiaSharp
```

## Coût et pièges
Gratuit. Sous Linux, ajouter le paquet `SkiaSharp.NativeAssets.Linux`, limité à certaines distributions.

## Ce que ce n'est pas
Pas un framework d'interface ni de graphiques statistiques : une API de dessin. Compiler le natif demande de nombreuses dépendances.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf projet .NET avec rendu d'images ; en Python, ce n'est pas ton outil.

