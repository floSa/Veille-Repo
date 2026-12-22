---
schema: 1
depot: slackhq/PanModal
source_readme_sha: 0917e2a930f2ea5d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [archivé, dernier commit ancien]
verdict: ignorer
---

# slackhq/PanModal

> **Feuilles modales glissantes pour iOS**, destinées aux développeurs d'applications Swift.

## Le problème
Construire à la main une feuille qui remonte du bas, avec gestes et défilement imbriqué, demande beaucoup de code délicat.

## Ce que ça fait vraiment
Présente n'importe quel `UIViewController` en feuille via `presentPanModal`.
Le protocole `PanModalPresentable` règle hauteurs courte et longue, et la transition des gestes vers un `UIScrollView` embarqué.

## Comment c'est branché
```mermaid
flowchart TD
  S["SampleViewController.swift"] --> EXT["UIViewController+PanModalPresenter.swift"]
  EXT --> DEL["PanModalPresentationDelegate.swift"]
  DEL --> CTRL["PanModalPresentationController.swift"]
  DEL --> ANIM["PanModalPresentationAnimator.swift"]
  CTRL --> DIM["DimmedView.swift"]
  CTRL --> CONT["PanContainerView.swift"]
```

## Essayer
Aucune commande shell documentée. Installation via CocoaPods (`pod 'PanModal'`), Carthage ou Swift Package Manager.

## Coût et pièges
Xcode requis. Cible iOS 10 et Swift 4.2 ; le dépôt est archivé, aucun correctif à attendre.

## Ce que ce n'est pas
Pas une solution maintenue pour les iOS récents. Sa compatibilité avec eux n'est pas documentée.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : composant d'interface iOS archivé, sans lien avec la donnée ou l'IA.

