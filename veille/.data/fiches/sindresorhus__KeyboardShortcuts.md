---
schema: 1
depot: sindresorhus/KeyboardShortcuts
source_readme_sha: 536eb156865e2950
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

# sindresorhus/KeyboardShortcuts

> **Paquet Swift** pour ajouter des raccourcis clavier globaux configurables à une application macOS.

## Le problème
Enregistrer un raccourci global et laisser l'utilisateur le choisir passe par de vieilles API Carbon.

## Ce que ça fait vraiment
Fournit un composant d'enregistrement pour SwiftUI et AppKit.
Stocke le choix dans `UserDefaults` et signale les conflits avec le système ou les menus.
Compatible bac à sable et Mac App Store, sans demande de permission.

## Comment c'est branché
```mermaid
flowchart TD
  N["Name.swift"] --> K["KeyboardShortcuts.swift"]
  R["Recorder.swift"] --> K
  RC["RecorderCocoa.swift"] --> K
  C["ConflictPolicy.swift"] --> K
  K --> H["HotKey.swift"]
  EX["Example MainScreen.swift"] --> R
```

## Essayer
Aucune commande shell. Ajouter `https://github.com/sindresorhus/KeyboardShortcuts` dans Swift Package Manager sous Xcode, puis :
```swift
KeyboardShortcuts.Recorder("Toggle Unicorn Mode:", name: .toggleUnicornMode)
```

## Coût et pièges
Gratuit, macOS 10.15 minimum. Éviter d'imposer un raccourci initial dans une application publique.

## Ce que ce n'est pas
Ce n'est pas une application de raccourcis ni un outil multiplateforme.
La touche Verr Maj ne peut pas être écoutée.

## Alternatives
- MASShortcut : plus ancien et mûr, avec davantage de traductions.

## Pour toi
À ignorer, sauf si tu écris une application macOS native, ce qui sort du travail data.

