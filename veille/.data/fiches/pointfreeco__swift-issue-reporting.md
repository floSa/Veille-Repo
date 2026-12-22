---
schema: 1
depot: pointfreeco/swift-issue-reporting
source_readme_sha: bf9e8357511f48b9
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

# pointfreeco/swift-issue-reporting

> **Signale les anomalies d'un code Swift en avertissements à l'exécution et échecs de test.**

## Le problème
Les chemins de code censés ne jamais s'exécuter passent inaperçus, ou font planter l'application.
Les bibliothèques veulent alerter sans arrêter le programme.

## Ce que ça fait vraiment
`reportIssue` produit un avertissement violet dans Xcode.
Des rapporteurs configurables déclenchent point d'arrêt, erreur fatale ou envoi personnalisé.
En contexte de test (Swift Testing ou XCTest), chaque signalement devient un échec.

## Comment c'est branché
```mermaid
flowchart TD
  RI["ReportIssue.swift"] --> IR["IssueReporter.swift"]
  IR --> DR["DefaultReporter.swift"]
  IR --> BR["BreakpointReporter.swift"]
  IR --> FR["FatalErrorReporter.swift"]
  RI --> TC["TestContext.swift"]
  TC --> XT["XCTest.swift et SwiftTesting.swift"]
```

## Essayer
Aucune commande documentée ; usage dans le code :
```swift
reportIssue("'items' should never be empty.")
```

## Coût et pièges
Gratuit ; réservé aux projets Swift.
Par défaut, l'application continue après signalement.

## Ce que ce n'est pas
Pas un service de suivi de plantages.
Pas un framework de test : il se branche sur ceux de Swift.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer hors développement Apple : rien pour Python ou le MLOps, même si l'idée des assertions non bloquantes est bonne.

