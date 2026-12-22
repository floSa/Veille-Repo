---
schema: 1
depot: pointfreeco/swift-navigation
source_readme_sha: f4d0f6093b4590f6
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

# pointfreeco/swift-navigation

> Outils de navigation pilotée par l'état pour SwiftUI, UIKit et AppKit.

## Le problème
Plusieurs optionnels de navigation permettent des états invalides ; UIKit ne pilote pas par l'état.

## Ce que ça fait vraiment
Navigation à partir d'une énumération unique, avec liaisons bidirectionnelles.
`observe` met à jour l'interface quand le modèle change.
Fonctionne depuis iOS 13 grâce à Perception.

## Comment c'est branché
```mermaid
flowchart TD
  OB["Observe.swift"] --> UB["UIBinding.swift"]
  M["CaseBindableMacro"] --> UB
  UB --> SU["SwiftUINavigation"]
  UB --> UK["UIKitNavigation"]
  UB --> AK["AppKitNavigation"]
  SU --> CS["CaseStudies"]
```

## Essayer
Ajouter le paquet dans Package.swift :
```bash
# .package(url: "https://github.com/pointfreeco/swift-navigation", from: "2.0.0")
```

## Coût et pièges
Swift requis. Aucun outil fourni pour les plateformes non Apple pour l'instant.

## Ce que ce n'est pas
Pas un framework d'architecture complet.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : développement d'applications Apple, hors périmètre.

