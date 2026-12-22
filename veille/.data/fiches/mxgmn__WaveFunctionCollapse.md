---
schema: 1
depot: mxgmn/WaveFunctionCollapse
source_readme_sha: f3136128c2e9c51b
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier]
verdict: surveiller
---

# mxgmn/WaveFunctionCollapse

> **Programme C#** générant des images localement semblables à un exemple, pour créateurs de contenu procédural.

## Le problème
Générer à la main des niveaux ou des textures cohérents avec un style donné est long.
Les synthèses de texture classiques ne garantissent pas que chaque motif local existe dans l'exemple.

## Ce que ça fait vraiment
Il compte les motifs NxN de l'image d'entrée, puis réduit pas à pas les possibilités de la case la moins incertaine et propage les contraintes.
Deux modèles : motifs superposés (un seul bitmap) ou tuiles avec règles d'adjacence et symétries.
L'algorithme s'étend aux dimensions supérieures et accepte des contraintes posées à l'avance.

## Comment c'est branché
```mermaid
flowchart TD
  S["samples.xml"] --> P["Program.cs"]
  P --> O["OverlappingModel.cs"]
  P --> T["SimpleTiledModel.cs"]
  X["tilesets XML"] --> T
  O --> M["Model.cs"]
  T --> M
  M --> I["images générées"]
```

## Essayer
```bash
dotnet run --configuration Release WaveFunctionCollapse.csproj
```

## Coût et pièges
.NET Core requis, seulement la bibliothèque standard. La propagation peut aboutir à une contradiction : le programme ne garantit pas de terminer avec une sortie.
Licence non identifiée par GitHub, à lire avant réutilisation.

## Ce que ce n'est pas
Pas de l'informatique quantique : les coefficients sont réels, l'inspiration est seulement métaphorique.
Pas adapté aux grandes textures en couleurs, selon l'auteur.

## Alternatives
- Kollapse : bibliothèque Kotlin, si l'on travaille sur la JVM.
- MarkovJunior : contient un modèle à tuiles 3D avec de nombreux exemples.

## Pour toi
À surveiller : technique élégante de génération sous contraintes, utile pour des données synthétiques spatiales, mais hors du quotidien data et MLOps.

