---
schema: 1
depot: rafsoh/dimeApp
source_readme_sha: fa9aa99d3286cdb1
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# rafsoh/dimeApp

> **Suivi des dépenses** personnelles pour iOS, gratuit, sans publicité.

## Le problème
Les applications de budget imposent souvent abonnement ou publicité.

## Ce que ça fait vraiment
Saisie de dépenses, budgets par catégorie, dépenses récurrentes, graphiques, widgets, verrouillage biométrique et synchronisation iCloud. Le schéma du code montre aussi un dossier de portage Android que le README ne mentionne pas.

## Comment c'est branché
```mermaid
flowchart TD
  A["AppDelegate.swift"] --> B["ContentView.swift"]
  B --> C["ExpenditureWidget"]
  D["Localizations"] --> B
  E["dimeTests"] --> B
  F["fastlane/Fastfile"] --> G["dime.xcodeproj"]
```

## Essayer
```bash
git clone https://github.com/rarfell/dimeApp.git
```
Puis ouvrir `dime.xcodeproj` dans Xcode.

## Coût et pièges
Gratuit sur l'App Store ; Xcode pour compiler. La synchronisation dépend d'iCloud.

## Ce que ce n'est pas
Pas un agrégateur bancaire ni un outil de comptabilité : la saisie est manuelle.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : application personnelle iOS, sans composant utile à la data.

