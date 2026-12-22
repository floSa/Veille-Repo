---
schema: 1
depot: wikimedia/wikipedia-ios
source_readme_sha: c7a8a4d3c8912b0e
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# wikimedia/wikipedia-ios

> Application iOS officielle de Wikipédia, ouverte aux contributeurs.

## Le problème
Lire Wikipédia sur iPhone dans de bonnes conditions demande une application dédiée et maintenue.

## Ce que ça fait vraiment
Écrans et logique dans `Wikipedia/Code`, cache et notifications dans WMF Framework.
Interface dans WMFComponents, données dans WMFData.
Widgets et stickers en extensions ; tests unitaires et d'interface.
Plusieurs schémas ciblent production, staging ou services locaux.

## Comment c'est branché
```mermaid
flowchart TD
  PROJ["Wikipedia.xcodeproj"] --> CODE["Wikipedia/Code"]
  CODE --> FW["WMF Framework"]
  CODE --> UI["WMFComponents"]
  UI --> DATA["WMFData"]
  WG["Widgets"] --> FW
  UT["WikipediaUnitTests"] --> CODE
```

## Essayer
```bash
./scripts/setup
```

## Coût et pièges
Gratuit. Il faut Xcode 16 ou plus, donc un Mac ; le script installe homebrew, SwiftLint et ClangFormat.
Les tests supposent un appareil en `en-US`.

## Ce que ce n'est pas
Pas un accès aux données de Wikipédia pour l'analyse : c'est un lecteur mobile.
Le serveur et les API vivent ailleurs.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : code mobile Swift et Objective-C, sans utilité pour exploiter le contenu Wikipédia.

