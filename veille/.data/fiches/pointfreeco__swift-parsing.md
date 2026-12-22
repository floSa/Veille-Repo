---
schema: 1
depot: pointfreeco/swift-parsing
source_readme_sha: c9f3b22eec42c75f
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

# pointfreeco/swift-parsing

> **Bibliothèque** Swift composant des analyseurs réversibles, pour développeurs qui transforment des données brutes.

## Le problème
En Swift, l'analyse de formats se fait au cas par cas, avec du code difficile à réutiliser.

## Ce que ça fait vraiment
Assemble de petits parseurs (`Parse`, `Many`, `OneOf`, `Prefix`) en parseurs complexes.
Fonctionne sur chaînes ou octets UTF-8.
`ParserPrinter` permet l'opération inverse : réimprimer des données structurées. Des benchmarks sont fournis.

## Comment c'est branché
```mermaid
flowchart TD
  BLD["Builders"] --> PRS["ParserPrinters"]
  PRS --> PAR["Parser.swift"]
  PAR --> PP["ParserPrinter.swift"]
  PAR --> ERR["ParsingError.swift"]
  CNV["Conversions"] --> PP
  TST["Tests/ParsingTests"] --> PRS
```

## Essayer
Aucune commande d'installation dans le README : voir la documentation de la bibliothèque.

## Coût et pièges
Gratuit. Les chiffres de performance dépendent de la machine et du format ; le parseur JSON d'exemple est bien plus lent que `JSONSerialization`.

## Ce que ce n'est pas
Pas un décodeur JSON de remplacement ni un outil de pipeline de données.
Swift uniquement.

## Alternatives
- Consumer : autre bibliothèque de parsing Swift citée.
- Sparse : idem.
- SwiftParsec : idem.

## Pour toi
À ignorer hors développement Swift : en data ou IA, l'analyse de formats se fait avec d'autres langages.

