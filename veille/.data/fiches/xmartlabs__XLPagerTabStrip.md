---
schema: 1
depot: xmartlabs/XLPagerTabStrip
source_readme_sha: 75d8e6b68172d8bf
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [dernier commit ancien]
verdict: ignorer
---

# xmartlabs/XLPagerTabStrip

> **Contrôleur conteneur iOS** pour passer d'un écran enfant à l'autre par onglets glissants.

## Le problème
Reproduire une barre d'onglets glissants façon Android sur iOS demande de gérer soi-même gestes, indicateur et cycle des contrôleurs.

## Ce que ça fait vraiment
Une classe de base gère le défilement entre contrôleurs enfants et la progression de l'indicateur.
Quatre variantes : barre de boutons, barre simple, contrôle segmenté, style Twitter.
Chaque enfant fournit un titre ou une image via `IndicatorInfoProvider`.
Styles et comportement (progressif ou d'un bloc) se règlent par propriétés.

## Comment c'est branché
```mermaid
flowchart TD
  INFO["IndicatorInfo.swift"] --> PTS["PagerTabStripViewController.swift"]
  BEH["PagerTabStripBehaviour.swift"] --> PTS
  PTS --> BBTN["ButtonBarPagerTabStripViewController.swift"]
  PTS --> BAR["BarPagerTabStripViewController.swift"]
  PTS --> SEG["SegmentedPagerTabStripViewController.swift"]
  BBTN --> BBV["ButtonBarView.swift"]
  BBV --> BBC["ButtonBarViewCell.swift"]
```

## Essayer
```bash
pod 'XLPagerTabStrip', '~> 9.0'
github "xmartlabs/XLPagerTabStrip" ~> 9.0
```
La première ligne va dans le Podfile, la seconde dans le Cartfile. SPM est aussi pris en charge.

## Coût et pièges
Gratuit (MIT). Il faut iOS 9.3+ et Xcode 10.2+, donc un Mac. Les réglages de style doivent être posés avant `super.viewDidLoad()`.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque SwiftUI : le README renvoie vers PagerTabStripView pour cela.
Le dernier push date de novembre 2023, avec 314 issues ouvertes.

## Alternatives
- PagerTabStripView : même idée écrite en SwiftUI.

## Pour toi
Ignorer : composant d'interface iOS, sans lien avec un travail data, IA ou MLOps.

