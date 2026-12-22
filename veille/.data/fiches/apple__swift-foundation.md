---
schema: 1
depot: apple/swift-foundation
source_readme_sha: 43a3c4b677691344
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# apple/swift-foundation

> **Implémentation partagée** des types de base de Swift, pour toutes les plateformes.

## Le problème
Sans base commune, dates, données, URL et JSON se comportent différemment selon la plateforme.

## Ce que ça fait vraiment
Fournit `FoundationEssentials` et `FoundationInternationalization` : `URL`, `Data`, `JSONDecoder`, `Locale`, `Calendar`.
Intégrée au système chez Apple et aux chaînes d'outils Swift ailleurs.
S'appuie sur une bibliothèque ICU dédiée et sur swift-collections.

## Comment c'est branché
```mermaid
flowchart TD
  C["_FoundationCShims"] --> E["FoundationEssentials"]
  MA["FoundationMacros"] --> E
  E --> I["FoundationInternationalization"]
  D["données ICU"] --> I
  P["Package.swift"] --> E
  T["Tests/"] --> E
```

## Essayer
Aucune commande dans le README. Utiliser `import FoundationEssentials` avec la chaîne d'outils installée.

## Coût et pièges
Compiler demande une chaîne d'outils Swift nightly correspondant à la branche.

## Ce que ce n'est pas
Ce n'est pas une dépendance à ajouter à ton projet : le README l'exclut, préférer la version fournie.

## Alternatives
- swift-corelibs-foundation : compatibilité avec les anciennes API hors plateformes Apple.

## Pour toi
À ignorer, car c'est une brique interne de l'écosystème Swift, loin de ta pile.

