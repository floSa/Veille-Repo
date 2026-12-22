---
schema: 1
depot: duckduckgo/apple-browsers
source_readme_sha: 9415c7830be2b737
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# duckduckgo/apple-browsers

> **Code source des navigateurs DuckDuckGo pour iOS et macOS et de leurs bibliothèques.**

## Le problème
Deux navigateurs sur deux plateformes doivent partager leurs fonctions sans les dupliquer.

## Ce que ça fait vraiment
Chaque application dépend de paquets locaux puis de `SharedPackages` : navigation, chat IA, VPN.
Des scénarios Maestro, des définitions de pixels et fastlane gèrent tests, mesure et livraison.

## Comment c'est branché
```mermaid
flowchart TD
  IOS["iOS/DuckDuckGo"] --> IL["iOS/LocalPackages"]
  MAC["macOS/DuckDuckGo"] --> ML["macOS/LocalPackages"]
  IL --> BSK["BrowserServicesKit"]
  ML --> BSK
  BSK --> INF["Infrastructure"]
  IOS --> AI["AIChat"]
  MAC --> VPN["VPN"]
```

## Essayer
```bash
git submodule update --init --recursive
cp iOS/Configuration/DuckDuckGoDeveloper.xcconfig iOS/Configuration/ExternalDeveloper.xcconfig
```

## Coût et pièges
macOS, Xcode, SwiftLint et un identifiant développeur Apple pour signer.

## Ce que ce n'est pas
Pas le moteur de recherche DuckDuckGo ni les navigateurs Android ou Windows.
Pas prévu comme bibliothèque grand public.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : code Swift de navigateur, hors de ton domaine ; utile seulement comme exemple de monorepo.

