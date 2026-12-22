---
schema: 1
depot: crest-browser/Crest
source_readme_sha: 88f92d33b123fcab
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# crest-browser/Crest

> **Navigateur** Apple séparant les usages en Espaces isolés, pour qui jongle entre comptes.

## Le problème
Un profil unique mêle travail, perso et recherche : mêmes cookies, mêmes connexions, mêmes distractions.

## Ce que ça fait vraiment
Chaque Espace a ses cookies, historique, onglets, identifiants et réglages.
Sur Mac, moteur Chromium modifié par défaut ou WebKit, avec extensions Chrome et blocage de publicités.
Split View, aperçu de liens, traduction locale, synchronisation iCloud optionnelle.
Le cœur est en C# compilé NativeAOT, les interfaces Apple en SwiftUI ; Windows est en alpha.

## Comment c'est branché
```mermaid
flowchart TD
  M["CrestMac/App"] --> SH["CrestShared/Features"]
  MB["CrestMobile/App"] --> SH
  SH --> I["CrestShared/Infrastructure"]
  I --> C["CrestContracts"]
  W["CrestDesktop/ui"] --> C
  C --> K["CrestCore/src"]
  M --> CH["CrestEngines/Chromium"]
```

## Essayer
```bash
brew install --cask crest-browser
git clone https://github.com/crest-browser/Crest.git
cd Crest
mise trust && mise install
mise run bootstrap
```

## Coût et pièges
macOS 15 ou iOS 26.1 minimum. Compiler exige un Mac Apple silicon et Xcode ; la compilation locale n'embarque que WebKit.

## Ce que ce n'est pas
Pas encore utilisable sous Linux, et Windows reste en alpha. La compatibilité des extensions varie. Beaucoup de tickets ouverts.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Intéressant seulement sur Mac pour isoler comptes clients et perso ; pour le reste de ton métier, rien à intégrer.

