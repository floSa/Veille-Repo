---
schema: 1
depot: SFSafeSymbols/SFSafeSymbols
source_readme_sha: 5d7175a41a9c3621
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# SFSafeSymbols/SFSafeSymbols

> **Accès typé** aux icônes SF Symbols d'Apple, pour développeurs Swift.

## Le problème
Les noms de symboles en chaînes de caractères provoquent des fautes et des plantages selon la version du système.

## Ce que ça fait vraiment
Expose chaque symbole comme valeur `SFSymbol` annotée de sa disponibilité, avec documentation dans le code, signalement des renommages et localisations. Un générateur produit les sources ; les symboles sont vérifiés en intégration continue.

## Comment c'est branché
```mermaid
flowchart TD
  A["SymbolsGenerator"] --> B["Sources/SFSafeSymbols"]
  C["Package.swift"] --> B
  D["podspec"] --> B
  E["Tests"] --> B
  F["Makefile"] --> A
```

## Essayer
```bash
swift package update
carthage update
pod install
```

## Coût et pièges
Fonctions effectives à partir d'iOS 13 et macOS 11. La sérialisation d'un symbole perd sa localisation statique explicite.

## Ce que ce n'est pas
Pas un jeu d'icônes : les dessins viennent du système Apple, avec leurs conditions d'usage.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : utile seulement en développement d'applications Apple.

