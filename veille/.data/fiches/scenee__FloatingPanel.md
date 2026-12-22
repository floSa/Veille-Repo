---
schema: 1
depot: scenee/FloatingPanel
source_readme_sha: 2cf5ec07a53f77a3
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# scenee/FloatingPanel

> **Composant iOS** de panneau coulissant à la Apple Plans, pour les développeurs Swift.

## Le problème
Reproduire un panneau glissant avec ancrages, suivi du défilement et gestes sans conflit d'Auto Layout est long à écrire.

## Ce que ça fait vraiment
Contrôleur conteneur avec ancrages (full, half, tip), quatre positions, panneaux multiples, présentation modale et suivi des scroll views. Utilisable en UIKit, SwiftUI et Objective-C. Le comportement et la disposition se personnalisent.

## Comment c'est branché
```mermaid
flowchart TD
  sui["Sources/SwiftUI/FloatingPanelView.swift"] --> ctl["Sources/Controller.swift"]
  ctl --> core["Sources/Core.swift"]
  core --> layout["Sources/Layout.swift"]
  core --> behav["Sources/Behavior.swift"]
  ctl --> surf["Sources/SurfaceView.swift"]
  ctl --> back["Sources/BackdropView.swift"]
```

## Essayer
```bash
pod 'FloatingPanel'
```
Ou via Swift Package Manager : `.package(url: "https://github.com/scenee/FloatingPanel", from: "3.2.4")`.

## Coût et pièges
Gratuit. Swift 5 ou plus et iOS 15 ou plus ; il faut un environnement Apple (Xcode).

## Ce que ce n'est pas
Pas un composant multiplateforme : iOS seulement. Ce n'est pas la feuille native d'Apple mais une réimplémentation tierce.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : c'est de l'interface iOS, sans lien avec les données ni les modèles.

