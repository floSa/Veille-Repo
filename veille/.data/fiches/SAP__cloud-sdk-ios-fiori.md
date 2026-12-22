---
schema: 1
depot: SAP/cloud-sdk-ios-fiori
source_readme_sha: 38131b2e582b3e4d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# SAP/cloud-sdk-ios-fiori

> **Composants SwiftUI** au design SAP Fiori pour les développeurs d'applications iOS d'entreprise.

## Le problème
Reproduire le langage de design Fiori à la main en SwiftUI est long.
Les projets UIKit veulent migrer sans changer d'apparence.

## Ce que ça fait vraiment
Trois modules : thème (couleurs et police 72), composants SwiftUI et graphiques.
Une bonne partie des composants est générée par Sourcery à partir de gabarits.
Une application de démonstration est fournie dans `Apps/Examples`.

## Comment c'est branché
```mermaid
flowchart TD
  PKG["Package.swift"] --> THEME["FioriThemeManager"]
  PKG --> CORE["FioriSwiftUICore"]
  PKG --> CHART["FioriCharts"]
  THEME --> CORE
  SRC["sourcery/stencils"] --> CORE
  CORE --> UI["FioriSwiftUI"]
  APPS["Apps/Examples"] --> CORE
```

## Essayer
Aucune commande : dans Xcode, `File > Swift Packages > Add Package Dependency...` avec l'URL du dépôt.

## Coût et pièges
Gratuit, Apache-2.0. Exige iOS 18 et Xcode 26, donc un Mac. Les polices doivent être enregistrées au démarrage.

## Ce que ce n'est pas
Ce n'est pas un remplacement complet de SAPFiori UIKit : plusieurs composants manquent (carte, code d'accès, etc.).
FioriCharts attend encore des spécifications de design.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : développement iOS d'entreprise, sans usage pour un profil data ou MLOps.

