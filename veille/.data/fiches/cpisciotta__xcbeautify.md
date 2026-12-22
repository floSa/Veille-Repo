---
schema: 1
depot: cpisciotta/xcbeautify
source_readme_sha: fd77b228dc392e1d
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# cpisciotta/xcbeautify

> **Formateur de logs** xcodebuild et swift test, pour développeurs Swift et leurs CI.

## Le problème
La sortie de xcodebuild est verbeuse et les erreurs y sont noyées.

## Ce que ça fait vraiment
Il colore et condense la sortie lue sur l'entrée standard.
Il produit des rapports JUnit.
Des rendus dédiés annotent GitHub Actions, TeamCity et Azure DevOps.

## Comment c'est branché
```mermaid
flowchart TD
  C["Xcbeautify.swift"] --> B["XCBeautifier.swift"]
  B --> P["Parser.swift"]
  P --> R["XCRegex.swift"]
  P --> F["Formatter.swift"]
  F --> T["TerminalRenderer.swift"]
  F --> G["GitHubActionsRenderer.swift"]
  B --> J["JUnitReporter.swift"]
```

## Essayer
```bash
brew install xcbeautify
set -o pipefail && xcodebuild [flags] | xcbeautify
swift test [flags] 2>&1 | xcbeautify
```

## Coût et pièges
Gratuit. Sans `pipefail`, le code d'erreur de xcodebuild est perdu en CI.

## Ce que ce n'est pas
Pas un outil de build ni de test. Utile seulement dans l'écosystème Swift.

## Alternatives
- xcpretty : outil comparable cité par l'auteur.

## Pour toi
À ignorer sauf si tu maintiens une CI iOS ou macOS.

