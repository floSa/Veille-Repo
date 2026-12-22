---
schema: 1
depot: lucaszischka/BottomSheet
source_readme_sha: 015331d3bd03628e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# lucaszischka/BottomSheet

> **Une feuille coulissante à plusieurs états pour applications SwiftUI.**

## Le problème
Les imitations de la feuille d'Apple Maps gardent souvent une hauteur fixe ou seulement deux états.

## Ce que ça fait vraiment
Ajoute un modificateur `.bottomSheet` avec un nombre libre de positions.
Hauteurs dynamiques, relatives à l'écran ou en pixels.
Gestes de glissement, flou de fond, fermeture, comportement de défilement à la Apple.

## Comment c'est branché
```mermaid
flowchart TD
  P["BottomSheetPosition.swift"] --> V["BottomSheetView.swift"]
  C["BottomSheetConfiguration.swift"] --> V
  M["ViewModifiers"] --> C
  A["BottomSheet.swift"] --> V
  V --> G["BottomSheetView+Gestures.swift"]
  V --> K["BottomSheetView+Calculations.swift"]
```

## Essayer
Aucune commande shell documentée hormis `pod install`, après ajout de `pod 'BottomSheetSwiftUI'` au Podfile.

```bash
pod install
```

## Coût et pièges
Demande iOS 13+, Swift 5.5 et Xcode 12.
Le défilement façon Apple peut scintiller si le contenu est petit ; le glissement du contenu gêne les `ScrollView`.

## Ce que ce n'est pas
Ce n'est pas un composant Apple : iOS 16 en a depuis ajouté un plus ou moins équivalent.
Il ne sert pas hors des plateformes Apple.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car un composant d'interface iOS n'a aucun rôle dans un travail data ou IA.

