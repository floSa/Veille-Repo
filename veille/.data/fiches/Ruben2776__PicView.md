---
schema: 1
depot: Ruben2776/PicView
source_readme_sha: 8926c73f19a36cf8
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# Ruben2776/PicView

> **Visionneuse d'images libre pour Windows et macOS**, avec conversion et redimensionnement par lots.

## Le problème
Les visionneuses système lisent mal certains formats et ne convertissent pas en lot.

## Ce que ça fait vraiment
Ouvre WEBP, AVIF, HEIC, PSD, SVG, archives CBZ et CBR.
Galerie, recadrage, renommage, données EXIF, conversion, compression et vignettes par lots.
Écrite en C# avec Avalonia, compilée en NativeAOT ; le README affirme ne collecter aucune donnée.

## Comment c'est branché
```mermaid
flowchart TD
  CORE["src/PicView.Core"] --> AV["src/PicView.Avalonia"]
  AV --> W["PicView.Avalonia.Win32"]
  AV --> M["PicView.Avalonia.MacOS"]
  FF["picview_ffmpeg.c"] --> CORE
  T["src/PicView.Tests"] --> CORE
  ADR["docs/adr"] -.-> AV
```

## Essayer
```bash
scoop bucket add extras
scoop install extras/picview
winget install picview
brew install picview
```

## Coût et pièges
Gratuit, dons demandés. La licence n'est pas identifiée par GitHub : à lire avant réutilisation du code.

## Ce que ce n'est pas
Pas un éditeur d'images ni un outil d'annotation de jeux de données. Aucun paquet Linux documenté.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer comme brique technique : c'est un confort de poste de travail, pas un outil de préparation de données scriptable.

