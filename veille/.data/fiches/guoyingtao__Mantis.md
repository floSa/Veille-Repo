---
schema: 1
depot: guoyingtao/Mantis
source_readme_sha: 4c0c571e4d477de7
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

# guoyingtao/Mantis

> **Une bibliothèque Swift de recadrage d'images pour applications iOS.**

## Le problème
Reproduire le recadrage de l'application Photos (rotation, formes, perspective) est long.

## Ce que ça fait vraiment
Recadrage avec rotation, retournement, ratios et formes variées.
Correction de perspective, annulation et rétablissement.
`CropInfo` sérialisable pour rejouer un recadrage hors ligne.
`MantisCore` applique ce recadrage sous macOS.

## Comment c'est branché
```mermaid
flowchart TD
  P["Package.swift"] --> M["Sources/Mantis"]
  P --> C["Sources/MantisCore"]
  M --> C
  E["MantisSwiftUIExample"] --> M
  T["Tests/MantisTests"] --> M
  TC["Tests/MantisCoreTests"] --> C
```

## Essayer
Aucune commande shell documentée. Ajouter `https://github.com/guoyingtao/Mantis-spm.git` via Swift Package Manager.

## Coût et pièges
iOS 17+, Xcode 16+. La 4.0 abandonne CocoaPods et Carthage.

## Ce que ce n'est pas
Ce n'est pas un éditeur d'images complet ni une interface de recadrage sous macOS.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer hors application iOS, car le recadrage interactif ne sert pas un pipeline d'images par lots côté serveur.

