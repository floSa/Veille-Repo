---
schema: 1
depot: dlemstra/Magick.NET
source_readme_sha: d660514488704e2a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# dlemstra/Magick.NET

> Liaison .NET d'ImageMagick pour manipuler des images sans l'installer.

## Le problème
Traiter de nombreux formats d'image en .NET sans installer ImageMagick sur la machine.

## Ce que ça fait vraiment
Paquets NuGet qui embarquent la bibliothèque native, en Q8, Q16 ou HDRI.
Variantes par plateforme, AnyCPU et OpenMP.
Ponts vers System.Drawing, WPF et Avalonia.

## Comment c'est branché
```mermaid
flowchart TD
  CORE["Magick.NET.Core"] --> MN["Magick.NET"]
  MN --> NAT["Magick.Native"]
  MN --> SD["SystemDrawing"]
  GEN["SourceGenerator"] --> MN
  MN --> PUB["publish NuGet"]
  TST["tests"] --> MN
```

## Essayer
Aucune commande documentée dans le README : installer un paquet NuGet, par exemple `Magick.NET-Q8-x64`.

## Coût et pièges
Gratuit, Apache-2.0. Les paquets OpenMP exigent un runtime externe sous Linux et macOS.

## Ce que ce n'est pas
Pas une bibliothèque Python.
Les builds de développement sont déconseillés en production.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : utile seulement en .NET, Python a ses propres liaisons.

