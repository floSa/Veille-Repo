---
schema: 1
depot: uias/Tabman
source_readme_sha: 84699771beb60133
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

# uias/Tabman

> **Bibliothèque Swift de barres d'onglets avec pagination pour applications iOS.**

## Le problème
UIKit n'offre pas de barre d'onglets paginée avec indicateur interactif.
Chaque équipe réécrit la même mécanique de défilement.

## Ce que ça fait vraiment
Un `TabmanViewController`, bâti sur Pageboy, affiche des pages avec une ou plusieurs barres.
Disposition, boutons et indicateur sont interchangeables par génériques Swift.
Les insets des contrôleurs enfants sont ajustés automatiquement.

## Comment c'est branché
```mermaid
flowchart TD
  spm["Package.swift"] --> lib["Sources/Tabman"]
  cfg["Tabman.xcconfig"] --> lib
  demo["Sources/iOS"] --> lib
  tests["Sources/TabmanTests"] --> lib
  jazzy[".jazzy.yaml"] --> docs["Docs/"]
```

## Essayer
Aucune commande documentée : ajout par Swift Package Manager dans Xcode.

## Coût et pièges
Gratuit ; iOS 14 minimum et Swift 6 avec Xcode 16.
Les types UIKit utilisés comme éléments ne se mettent pas à jour dynamiquement.

## Ce que ce n'est pas
Ce n'est pas un composant SwiftUI : l'usage documenté est UIKit.
Les barres posées dans des vues personnalisées n'ont pas d'insets automatiques.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour un profil data / IA : composant d'interface iOS sans rapport avec la donnée ni les modèles.

