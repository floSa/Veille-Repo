---
schema: 1
depot: exyte/PopupView
source_readme_sha: c7d9c6ecc74d6aa9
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

# exyte/PopupView

> Bibliothèque SwiftUI pour toasts, popups et feuilles, pour développeurs Apple.

## Le problème
SwiftUI ne fournit pas de popups personnalisables empilables.

## Ce que ça fait vraiment
Modificateur `.popup` avec positions, animations, fermeture automatique et glisser pour fermer.
Affichage en overlay, feuille ou UIWindow.
Un projet d'exemple montre chaque type.

## Comment c'est branché
```mermaid
flowchart TD
  A1["PublicAPI.swift"] --> A2["PublicModifiers.swift"]
  A2 --> C1["PopupModifier.swift"]
  C1 --> C2["PopupBody.swift"]
  C1 --> U1["WindowManager.swift"]
  C2 --> U2["DragToDismissHelper.swift"]
  A2 --> U4["ScrollPopupModifier.swift"]
```

## Essayer
```swift
.package(url: "https://github.com/exyte/PopupView.git")
```

## Coût et pièges
Gratuit, MIT. iOS 15 ou plus ; en mode `.window`, les `@State` ne se rafraîchissent pas comme attendu.

## Ce que ce n'est pas
Pas multiplateforme hors Apple.
La version 5 change l'API : migration à prévoir.

## Alternatives
- AnchoredPopup : popup qui naît d'un bouton, du même éditeur.

## Pour toi
À ignorer : interface iOS, sans lien avec tes activités.

