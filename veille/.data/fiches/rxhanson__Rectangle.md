---
schema: 1
depot: rxhanson/Rectangle
source_readme_sha: fccd6fd865d40900
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier]
verdict: adopter
---

# rxhanson/Rectangle

> **Gestionnaire** de fenêtres macOS par raccourcis et zones d'aimantation, inspiré de Spectacle.

## Le problème
macOS rend le placement précis des fenêtres en grille fastidieux à la souris.

## Ce que ça fait vraiment
Raccourcis et glisser vers les bords pour moitiés, quarts, tiers et maximisation.
Disposition en lignes ou colonnes, applications ignorées, actions par URL `rectangle://`.
Import et export de la configuration en JSON.

## Comment c'est branché
```mermaid
flowchart TD
  A["AppDelegate.swift"] --> S["SettingsWindow"]
  A --> C["WindowCalculation"]
  C --> U["Utilities"]
  C --> W["WindowAnimation"]
  T["RectangleTests"] --> C
```

## Essayer
```bash
brew install --cask rectangle
open -g "rectangle://execute-action?name=left-half"
```

## Coût et pièges
Gratuit ; autorisation d'accessibilité requise, macOS 10.15 minimum.
Licence à vérifier.

## Ce que ce n'est pas
Ne déplace pas les fenêtres entre bureaux : Apple n'offre pas d'API publique.
Certaines applications imposent une taille minimale.

## Alternatives
- Rectangle Pro : ajoute le déplacement entre espaces.
- Spectacle : projet d'origine.

## Pour toi
Gain direct sur un Mac avec notebooks et terminaux côte à côte, pour aucun coût.

