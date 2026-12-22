---
schema: 1
depot: AppPear/ChartView
source_readme_sha: dfea3927861c230f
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

# AppPear/ChartView

> **Graphiques composables SwiftUI** pour applications iOS, destinés aux développeurs Swift.

## Le problème
Obtenir des graphiques personnalisables et interactifs en SwiftUI demande d'écrire axes, grille et gestes soi-même.

## Ce que ça fait vraiment
Courbes, barres et graphiques combinés assemblés par modificateurs, avec interaction, sources de données en flux et mode performance pour grands volumes. La version 2.0.0 rompt avec l'API 1.x.

## Comment c'est branché
```mermaid
flowchart TD
  pkg["Package.swift"] --> src["Sources/SwiftUICharts"]
  src --> priv["PrivacyInfo.xcprivacy"]
  tests["Tests/SwiftUIChartsTests"] --> src
  ex["Examples/SwiftUIChartsShowcase"] --> src
  wiki["docs/wiki"] --> src
```

## Essayer
Aucune commande documentée : ajouter `https://github.com/AppPear/ChartView` dans Swift Package Manager, tag `2.0.0`.

## Coût et pièges
Gratuit. iOS 13 ou plus ; la migration depuis 1.x est cassante et les anciens types ne doivent plus être utilisés.

## Ce que ce n'est pas
Pas une bibliothèque de visualisation d'analyse : uniquement de l'affichage dans une application Apple.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour la data : tes graphiques se font en Python ou en web, pas en Swift.

