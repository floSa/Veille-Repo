---
schema: 1
depot: pauljoda/Crest
source_readme_sha: c2a15ed472b20739
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# pauljoda/Crest

> **Navigateur Mac, iPhone et iPad** organisé en Espaces isolés, chacun avec ses comptes.

## Le problème
Un navigateur classique mélange connexions, onglets et distractions dans un seul conteneur.

## Ce que ça fait vraiment
Chaque Espace a ses cookies, historique, identifiants et réglages propres.
Sur Mac, les pages s'ouvrent dans Chromium ou WebKit ; iPhone et iPad utilisent WebKit.
Il propose vue partagée, aperçu, traduction locale et synchronisation iCloud. Le cœur est en C#, l'interface en Swift.

## Comment c'est branché
```mermaid
flowchart TD
  UI["BrowserPage.swift"] --> SP["Device.cs Espaces"]
  UI --> NAV["LoadAddress.cs"]
  NAV --> BR["CrestCore.swift"]
  BR --> EG["Engines.swift"]
  EG --> WK["WebKit ou Chromium"]
  SP --> ST["SessionState.cs"]
  ST --> SS["SessionStorage.cs"]
```

## Essayer
```bash
brew install --cask crest-browser
git clone https://github.com/pauljoda/Crest.git
cd Crest
Scripts/bootstrap.sh
open Crest.xcodeproj
```

## Coût et pièges
Gratuit, MPL-2.0. Mac Apple silicon sous macOS 26.1 ou iOS 26.1 minimum.
La compilation demande Xcode, XcodeGen et un SDK .NET.

## Ce que ce n'est pas
Ce n'est pas un navigateur pour Windows ou Linux.
La version compilée sur place n'embarque que WebKit ; la compatibilité des extensions varie.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour le métier, car c'est un navigateur personnel réservé à des systèmes Apple très récents.

