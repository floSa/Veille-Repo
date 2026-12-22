---
schema: 1
depot: jessesquires/ReactiveCollectionsKit
source_readme_sha: 5652e68a5ed510fc
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# jessesquires/ReactiveCollectionsKit

> **Bibliothèque Swift pour piloter des UICollectionView iOS de façon déclarative, destinée aux développeurs.**

## Le problème
Avec `UICollectionViewDiffableDataSource`, UIKit gère l'identité des éléments mais pas leurs changements de contenu.
Il faut suivre soi-même les propriétés modifiées et recharger les cellules concernées.

## Ce que ça fait vraiment
On décrit la collection par des view models immuables (cellules, sections, vues supplémentaires).
Le `CollectionViewDriver` compare avec l'ancien modèle, calcule le snapshot et anime la mise à jour.
Enregistrement et réutilisation des cellules sont automatiques. Aucune dépendance tierce ; pas de `UITableView`.

## Comment c'est branché
```mermaid
flowchart TD
  cvm["CollectionViewModel.swift"] --> svm["SectionViewModel.swift"]
  svm --> cell["CellViewModel.swift"]
  cvm --> drv["CollectionViewDriver.swift"]
  drv --> dds["DiffableDataSource.swift"]
  dds --> snap["DiffableSnapshot.swift"]
  drv --> reg["ViewRegistration.swift"]
```

## Essayer
Aucune commande shell documentée. L'ajout se fait par Swift Package Manager (`.package(url: "https://github.com/jessesquires/ReactiveCollectionsKit.git", from: "0.1.0")`) ou via Xcode.

## Coût et pièges
Gratuit (MIT). Exige iOS 16+, Swift 6, Xcode 26 et SwiftLint.
Ne pas appeler `reloadData()` ni les méthodes de délégué ou de source de données de la collection.

## Ce que ce n'est pas
Ni une bibliothèque SwiftUI, ni une gestion de tableaux `UITableView`.
La version citée pour l'installation est 0.1.0.

## Alternatives
- jessesquires/ReactiveCollectionsKit est présenté comme successeur d'IGListKit : ce dernier reste l'option pour du code Objective-C.
- ReactiveLists : ancien prédécesseur déclaratif, sur d'anciennes API UIKit.
- JSQDataSourcesKit : prédécesseur abandonné, sans diffing.

## Pour toi
Ignorer : c'est de l'interface iOS en Swift, sans lien avec la donnée, l'IA ou le MLOps.

