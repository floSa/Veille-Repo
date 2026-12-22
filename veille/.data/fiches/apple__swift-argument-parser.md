---
schema: 1
depot: apple/swift-argument-parser
source_readme_sha: 9e5228fd51758b7a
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

# apple/swift-argument-parser

> Bibliothèque Swift officielle pour déclarer des interfaces en ligne de commande typées.

## Le problème
Analyser les arguments à la main produit des messages d'erreur pauvres et une aide jamais à jour.

## Ce que ça fait vraiment
On annote les propriétés d'un type avec `@Argument`, `@Option` ou `@Flag`. La bibliothèque découpe la ligne de commande, remplit le type et appelle `run()`. Elle génère aide, messages d'usage et complétions shell. Les sous-commandes et l'asynchrone sont pris en charge.

## Comment c'est branché
```mermaid
flowchart TD
  P["Argument, Option, Flag"] --> PA["ParsableArguments.swift"]
  PA --> PC["ParsableCommand.swift"]
  PC --> CP["CommandParser.swift"]
  CP --> SA["SplitArguments.swift"]
  PC --> HG["HelpGenerator.swift"]
```

## Essayer
Aucune commande d'installation ; dépendance SwiftPM :
```swift
.package(url: "https://github.com/apple/swift-argument-parser", from: "1.7.0")
```

## Coût et pièges
Gratuit. Une version mineure peut exiger une chaîne Swift plus récente.

## Ce que ce n'est pas
Ce n'est pas un cadre d'interface terminal. Le texte exact de l'aide n'est pas une API stable.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si vous écrivez des outils en Swift, ce qui est rare en data et MLOps.

