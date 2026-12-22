---
schema: 1
depot: apple/swift-system
source_readme_sha: 7eeb5d1c7987697d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# apple/swift-system

> **Bibliothèque Swift** d'interfaces typées aux appels système, pour développeurs de bas niveau.

## Le problème
Appeler les API C du système depuis Swift expose des types peu sûrs et peu expressifs.

## Ce que ça fait vraiment
Elle fournit des types comme `FilePath` et `FileDescriptor` pour ouvrir, écrire et fermer des fichiers.
Chaque plateforme expose ses propres API, sans abstraction multiplateforme.
La stabilité du code source est garantie sur Darwin et POSIX, pas sur Windows. SwiftNIO et SwiftPM sont les cibles visées.

## Comment c'est branché
```mermaid
flowchart TD
  pkg["Package.swift"] --> sys["Sources/System"]
  sys --> csys["Sources/CSystem shims.c"]
  sys --> stat["Sources/CSystemStatFS"]
  tests["Tests/SystemTests"] --> sys
  prop["Proposals/"] --> sys
```

## Essayer
Aucune commande shell documentée : on ajoute `.package(url: "https://github.com/apple/swift-system", from: "1.8.0")` dans `Package.swift`.

## Coût et pièges
Gratuit. Les versions 1.7 et 1.8 exigent Swift 6.1 (Xcode 16.3).
Une version mineure peut relever la version minimale de la chaîne d'outils.

## Ce que ce n'est pas
Ce n'est pas une couche de portabilité : les `#if os()` restent nécessaires.
Les déclarations préfixées d'un tiret bas ne font pas partie de l'API publique.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Sans intérêt sauf si tu écris du Swift système, ce qui sort du périmètre data et MLOps.

