---
schema: 1
depot: pujiaxin33/JXSegmentedView
source_readme_sha: de5caa074c92a231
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

# pujiaxin33/JXSegmentedView

> **Vue segmentée défilante avec pages liées, pour applications iOS en Swift.**

## Le problème
Les barres de catégories défilantes des applications mobiles ne sont pas fournies par UIKit.
Synchroniser barre et contenu est fastidieux.

## Ce que ça fait vraiment
Une vue segmentée affiche titres, images, nombres ou points selon la source de données choisie.
Les indicateurs suivent un protocole commun et sont extensibles.
Un conteneur charge les listes à la demande et gère leur cycle de vie.

## Comment c'est branché
```mermaid
flowchart TD
  sv["JXSegmentedView.swift"] --> ds["JXSegmentedBaseDataSource.swift"]
  ti["JXSegmentedTitleDataSource"] --> ds
  ds --> cell["JXSegmentedBaseCell.swift"]
  sv --> proto["JXSegmentedIndicatorProtocol.swift"]
  line["JXSegmentedIndicatorLineView.swift"] --> proto
  sv --> lc["JXSegmentedListContainerView.swift"]
```

## Essayer
```bash
pod repo update
pod install
```

## Coût et pièges
Gratuit ; iOS 9 et Swift 5 annoncés, après ajout du pod dans le Podfile.
La source de données doit être retenue par une propriété, sinon elle est libérée.

## Ce que ce n'est pas
Ce n'est pas du SwiftUI.
La documentation est surtout en chinois, malgré un document anglais annoncé.

## Alternatives
- JXCategoryView : la version Objective-C.

## Pour toi
À ignorer : composant d'interface iOS peu actif, sans rapport avec un profil data / IA.

