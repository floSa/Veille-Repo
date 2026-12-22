---
schema: 1
depot: markiv/SwiftUI-Shimmer
source_readme_sha: 02f9eb6c565341f3
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# markiv/SwiftUI-Shimmer

> **Modificateur SwiftUI** qui ajoute un scintillement de chargement à n'importe quelle vue.

## Le problème
Indiquer un chargement avec un squelette animé oblige à écrire l'animation soi-même.

## Ce que ça fait vraiment
`.shimmering()` anime un dégradé sur la vue, avec durée, taille de bande, mode masque, fond ou surimpression.
Il se combine avec `.redacted` pour des squelettes.

## Comment c'est branché
```mermaid
flowchart TD
  P["Package.swift"] --> S["Shimmer.swift"]
  D["podspec"] --> S
  R["README.md"] --> S
  V["vue SwiftUI"] --> S
  S --> G["dégradé animé"]
```

## Essayer
```swift
import Shimmer
Text("SwiftUI Shimmer").shimmering()
```

## Coût et pièges
Gratuit. Installation par Swift Package Manager ou CocoaPods.

## Ce que ce n'est pas
Ce n'est pas un système de squelettes complet ni une solution UIKit.

## Alternatives
- UIView-Shimmer : cité pour les projets UIKit.

## Pour toi
À ignorer, sauf application SwiftUI : c'est un effet visuel.

