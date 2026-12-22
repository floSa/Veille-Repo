---
schema: 1
depot: kaishin/Gifu
source_readme_sha: 3cd6f1f70bd88c01
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, dernier commit ancien]
verdict: ignorer
---

# kaishin/Gifu

> Bibliothèque Swift qui anime des GIF dans UIKit en limitant la mémoire, pour développeurs iOS.

## Le problème
Animer de gros GIF en gardant toutes les trames en mémoire sature l'application.

## Ce que ça fait vraiment
Un `Animator` s'appuie sur un `FrameStore` qui ne garde que la trame courante et les suivantes.
Le protocole `GIFAnimatable` ajoute l'animation à toute sous-classe de `UIView`.
La classe `GIFImageView` couvre le cas simple.
Elle vise iOS, tvOS et visionOS.

## Comment c'est branché
```mermaid
flowchart TD
  view["GIFImageView.swift"] --> prot["GIFAnimatable.swift"]
  prot --> anim["Animator.swift"]
  anim --> store["FrameStore.swift"]
  store --> frame["AnimatedFrame.swift"]
  store --> help["ImageSourceHelpers.swift"]
```

## Essayer
Aucune commande shell documentée : ajouter la dépendance Swift Package Manager `https://github.com/kaishin/Gifu.git`, à partir de 4.0.0.

## Coût et pièges
Gratuit ; Swift 5.9 et Xcode 14 minimum, iOS 14 ou tvOS 14.

## Ce que ce n'est pas
Pas un décodeur d'images général ni un module pour SwiftUI documenté.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : composant d'interface iOS, hors de tout périmètre data ou IA.

