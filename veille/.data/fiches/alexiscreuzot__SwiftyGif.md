---
schema: 1
depot: alexiscreuzot/SwiftyGif
source_readme_sha: efbaebe5e8ea316f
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

# alexiscreuzot/SwiftyGif

> **Moteur d'affichage de GIF** pour applications iOS et macOS, destiné aux développeurs Swift.

## Le problème
Les catalogues d'assets Xcode ne reconnaissent pas les GIF, et leur animation consomme mémoire et processeur.

## Ce que ça fait vraiment
Extensions de `UIImage` et `UIImageView` pour charger des GIF locaux ou distants.
Contrôle de la lecture, délégué pour le cycle de vie.
Réglages `levelOfIntegrity` et `memoryLimit` pour arbitrer mémoire et processeur.

## Comment c'est branché
```mermaid
flowchart TD
  UI["UIImage+SwiftyGif.swift"] --> UV["UIImageView+SwiftyGif.swift"]
  UV --> MG["SwiftyGifManager.swift"]
  NI["NSImageView+SwiftyGif.swift"] --> MG
  UI --> ER["SwiftyGifError.swift"]
  TS["SwiftyGifTests.swift"] --> UV
  PS["Package.swift"] --> UV
```

## Essayer
Aucune commande shell : l'installation passe par CocoaPods (`pod 'SwiftyGif'`), Carthage ou Swift Package Manager.

## Coût et pièges
Gratuit, MIT. Les mesures de performance du README datent d'un iPhone 6S et iOS 9.3.1 : ne pas les tenir pour actuelles.

## Ce que ce n'est pas
Pas un composant SwiftUI natif : le README propose un `UIViewRepresentable` à copier.
Pas d'éditeur ni de convertisseur de GIF.

## Alternatives
Aucune alternative recommandée ; le README compare ses mesures à FLAnimatedImage, non listé comme dépôt.

## Pour toi
À ignorer : brique d'interface Swift, sans usage pour un profil data ou MLOps.

