---
schema: 1
depot: auth0/SimpleKeychain
source_readme_sha: 0247618141cd0daf
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# auth0/SimpleKeychain

> **Enveloppe Swift** du trousseau Apple pour stocker des secrets par clé.

## Le problème
L'API Keychain native est verbeuse et source d'erreurs pour conserver un jeton.

## Ce que ça fait vraiment
Enregistre, lit, liste et supprime des chaînes ou données, avec niveaux d'accessibilité et erreurs typées. Distribuée par Swift Package Manager, CocoaPods et Carthage.

## Comment c'est branché
```mermaid
flowchart TD
  PS["Package.swift"] --> SK["SimpleKeychain.swift"]
  PD["SimpleKeychain.podspec"] --> SK
  SK --> AC["Accessibility.swift"]
  SK --> ER["SimpleKeychainError.swift"]
  TS["SimpleKeychainSpec.swift"] --> SK
```

## Essayer
```bash
pod install
carthage bootstrap --use-xcframeworks
```

## Coût et pièges
Gratuit. Exige Xcode 26, Swift 6 et iOS 16 ou macOS 13 minimum ; les versions anciennes sont abandonnées en version mineure.

## Ce que ce n'est pas
Ce n'est pas un service d'authentification Auth0, ni une solution hors écosystème Apple.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf développement d'application Apple : rien à en tirer pour la data.

