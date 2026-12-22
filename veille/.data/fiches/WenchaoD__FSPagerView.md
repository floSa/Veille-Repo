---
schema: 1
depot: WenchaoD/FSPagerView
source_readme_sha: 4cf5f040fe04228d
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

# WenchaoD/FSPagerView

> **Un composant de défilement de pages** pour iOS et tvOS : bannières, vitrines, écrans d'accueil.

## Le problème
Écrire un carrousel infini, automatique et animé sur `UICollectionView` est répétitif.
Les transitions 3D demandent un layout sur mesure.

## Ce que ça fait vraiment
Offre défilement infini et automatique, horizontal ou vertical, avec des cellules personnalisables.
Fournit neuf transformations (fondu, zoom, cube, cover flow) et un indicateur de pages configurable.
S'utilise en Swift et Objective-C, par code ou Interface Builder.

## Comment c'est branché
```mermaid
flowchart TD
  pv["Sources/FSPagerView.swift"] --> cv["FSPagerCollectionView.swift"]
  cv --> lay["FSPageViewLayout.swift"]
  lay --> tr["FSPageViewTransformer.swift"]
  pv --> cell["FSPagerViewCell.swift"]
  pv --> pc["FSPageControl.swift"]
  oc["FSPagerViewObjcCompat.m"] --> pv
```

## Essayer
Installation par CocoaPods (`pod 'FSPagerView'`), Carthage (`github "WenchaoD/FSPagerView"`) ou copie du dossier `Sources`.
Aucune commande shell dans le README.

## Coût et pièges
Gratuit ; demande Xcode. Dernier push début 2025 et 184 issues ouvertes : compatibilité avec les iOS récents à tester.

## Ce que ce n'est pas
Ce n'est pas un composant SwiftUI.
Ce n'est pas un projet activement entretenu.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : composant d'interface iOS, hors du champ data, IA et MLOps.

