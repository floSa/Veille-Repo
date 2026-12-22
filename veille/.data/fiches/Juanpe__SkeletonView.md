---
schema: 1
depot: Juanpe/SkeletonView
source_readme_sha: 08a7d4e839bf4c1f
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

# Juanpe/SkeletonView

> **Bibliothèque Swift** qui affiche des squelettes animés sur les vues iOS pendant les chargements.

## Le problème
Pendant une requête réseau, l'utilisateur voit un écran vide ou un simple indicateur d'attente.
Il ne sait pas quel contenu arrive ni comment il sera disposé.

## Ce que ça fait vraiment
On marque les vues `isSkeletonable`, puis on appelle `showSkeleton` en version unie, dégradée ou animée.
La récursion parcourt l'arbre des vues ; des constructeurs créent des couches animées (`SkeletonLayer`).
Les `UITableView` et `UICollectionView` passent par des protocoles de source de données dédiés.
Couleurs, lignes de texte simulées et transitions sont réglables, par code ou Interface Builder.

## Comment c'est branché
```mermaid
flowchart TD
  SV["API/SkeletonView.swift"] --> UX["Internal/UIKitExtensions"]
  CP["Collections/TableViews"] --> UX
  UX --> FH["SkeletonFlowHandler.swift"]
  FH --> TN["SkeletonTreeNode.swift"]
  FH --> LB["SkeletonLayerBuilders"]
  LB --> SL["SkeletonLayer.swift"]
  AP["SkeletonAppearance.swift"] --> SL
```

## Essayer
```bash
pod 'SkeletonView'
github "Juanpe/SkeletonView"
```
La première ligne va dans le Podfile, la seconde dans le Cartfile ; Swift Package Manager est aussi documenté.

## Coût et pièges
Gratuit, mais il faut Xcode et un projet iOS ou tvOS 9+. Le conteneur doit être `isSkeletonable`, sinon la récursion s'arrête.
Avec des cellules à hauteur automatique, `estimatedRowHeight` est obligatoire.

## Ce que ce n'est pas
Ni un gestionnaire de chargement ni un outil multiplateforme : il ne fait que l'habillage visuel UIKit.
Le README ne documente pas d'usage avec SwiftUI.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, car c'est un composant d'interface iOS sans lien avec la donnée, l'IA ou le MLOps.

