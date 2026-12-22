---
schema: 1
depot: apple/swift-temporal-sdk
source_readme_sha: dd28db14091e3197
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# apple/swift-temporal-sdk

> **SDK Swift pour écrire des workflows et activités durables exécutés par un serveur Temporal.**

## Le problème
Les traitements longs doivent survivre aux pannes, reprendre et réessayer sans code de reprise écrit à la main.

## Ce que ça fait vraiment
Fournit des macros `@Workflow` et `@Activity`, un worker qui exécute le code et un client qui lance les workflows. Couvre aussi la planification, le rejeu, les tests et l'observabilité. Fonctionne sous Linux, macOS et iOS.

## Comment c'est branché
```mermaid
flowchart TD
  DEV["Workflows et activités"] --> WORKER["TemporalWorker.swift"]
  WORKER --> STATE["WorkflowStateMachineStorage.swift"]
  WORKER --> ACT["ActivityWorker.swift"]
  CLIENT["TemporalClient.swift"] --> SERVER["Serveur Temporal"]
  STATE --> CONV["DataConverter.swift"]
  REPLAY["WorkflowReplayer.swift"]
```

## Essayer
```bash
swift build
swift test
temporal server start-dev
cd Examples/Greeting
swift run GreetingExample
```

## Coût et pièges
Swift 6.2+ et, sur Mac, macOS 15+. Il faut un serveur Temporal et sa CLI pour exécuter quoi que ce soit.

## Ce que ce n'est pas
Ce n'est pas le serveur Temporal. Ce n'est pas un orchestrateur de pipelines data prêt à l'emploi.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, sauf backend Swift, car Temporal s'utilise d'ordinaire depuis Python dans les pipelines data et IA.

