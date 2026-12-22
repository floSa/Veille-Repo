---
schema: 1
depot: runjuu/InputSourcePro
source_readme_sha: 7136a80e57f48ecd
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# runjuu/InputSourcePro

> **Utilitaire macOS qui change la langue de saisie** selon l'application ou le site actif.

## Le problème
Qui écrit en plusieurs langues tape souvent dans la mauvaise disposition après un changement d'application.

## Ce que ça fait vraiment
Source de saisie par application ou par site, indicateur à l'écran, ponctuation anglaise forcée.
Bascule aussi le mode des touches de fonction par application et propose des raccourcis.

## Comment c'est branché
```mermaid
flowchart TD
  AD["AppDelegate.swift"] --> AV["ApplicationVM.swift"]
  AV --> AX["Accessibility.swift"]
  AV --> IS["InputSourceVM.swift"]
  IS --> SW["InputSourceSwitcher.swift"]
  AV --> IV["IndicatorVM.swift"]
  IV --> FW["FloatWindowController.swift"]
  PV["PreferencesVM.swift"] --> MS["MainStorage.swift"]
```

## Essayer
```bash
brew install --cask input-source-pro
```

## Coût et pièges
Gratuit, macOS seulement, accès aux API d'accessibilité. Compiler demande Xcode 27 ou plus récent.

## Ce que ce n'est pas
Pas un clavier ni une méthode de saisie : il sélectionne celles du système.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu alternes plusieurs alphabets sur Mac : confort personnel, rien pour le métier.

