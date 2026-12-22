---
schema: 1
depot: exyte/SVGView
source_readme_sha: 765f5cda3935c16c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# exyte/SVGView

> **Bibliothèque SwiftUI** pour afficher des fichiers SVG et interagir avec leurs éléments.

## Le problème
SwiftUI ne permet pas de manipuler simplement les éléments d'un SVG.

## Ce que ça fait vraiment
Elle analyse un SVG et le transforme en vues SwiftUI.
On retrouve un élément par son identifiant pour ajouter des gestes, le modifier ou l'animer.
La couverture des normes SVG est suivie par des tests W3C et reste partielle.

## Comment c'est branché
```mermaid
flowchart TD
  pkg["Package.swift"] --> par["Source/Parser"]
  par --> mod["Source/Model"]
  mod --> ui["Source/UI"]
  mod --> ser["Serializer.swift"]
  t11["SVG11Tests.swift"] --> par
  bt["BaseTestCase.swift"] --> w3c["SVGViewTests/w3c"]
```

## Essayer
Aucune commande shell. Avec Swift Package Manager :
```bash
# Package.swift
.package(url: "https://github.com/exyte/SVGView.git")
```

## Coût et pièges
Gratuit, MIT. Requiert iOS 14, watchOS 7 ou macOS 11, et Xcode 12.
Tester ses propres SVG, le support complet n'est qu'un objectif.

## Ce que ce n'est pas
Ce n'est pas un éditeur de SVG.
Ce n'est pas portable hors des plateformes Apple.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car c'est une brique d'interface Apple sans usage pour un travail data ou MLOps.

