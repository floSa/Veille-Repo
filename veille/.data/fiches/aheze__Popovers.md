---
schema: 1
depot: aheze/Popovers
source_readme_sha: 3ad6944740375ed8
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# aheze/Popovers

> **Bibliothèque de popovers** pour iOS, en SwiftUI ou UIKit, sans dépendance.

## Le problème
Les popovers et menus système d'iOS sont peu personnalisables, et `Menu` n'existe qu'à partir d'iOS 14.

## Ce que ça fait vraiment
Affiche une vue quelconque au-dessus du contenu, attachée à une source ou en image dans l'image.
Gère plusieurs popovers, transitions, fermeture par geste et accessibilité VoiceOver.
Fournit des modèles d'alerte et de menu, compatibles iOS 13.

## Comment c'est branché
```mermaid
flowchart TD
  MD["Modifiers.swift"] --> PO["Popover.swift"]
  PO --> PA["Popover+Attributes.swift"]
  PA --> PP["Popover+Positioning.swift"]
  PO --> PM["PopoverModel.swift"]
  PM --> PW["PopoverWindows.swift"]
  MN["Menu.swift"] --> PO
```

## Essayer
Aucune commande shell : ajouter `https://github.com/aheze/Popovers` via Swift Package Manager, ou `pod 'Popovers'`.

## Coût et pièges
Gratuit, MIT, iOS 13+. Passer une variable sans `Binding` peut empêcher la mise à jour du popover.

## Ce que ce n'est pas
Pas multiplateforme.
Pas maintenu activement : dernier push en février 2025.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : composant d'interface iOS, sans lien avec la data.

