---
schema: 1
depot: apple/swift-distributed-tracing
source_readme_sha: 4b94dd051e59fef4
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

# apple/swift-distributed-tracing

> **API commune de traçage distribué en Swift, pour auteurs de bibliothèques et services serveur.**

## Le problème
Sans interface commune, chaque bibliothèque Swift devrait être instrumentée séparément pour chaque outil de traçage.

## Ce que ça fait vraiment
Fournit les types Tracer et Instrument. Les bibliothèques instrumentent leur code une fois, et un traceur concret est branché au démarrage. Le contexte se propage via ServiceContext. Un traceur en mémoire sert aux tests ; swift-otel exporte vers OpenTelemetry.

## Comment c'est branché
```mermaid
flowchart TD
  EX["Samples/Dinner main.swift"] --> WT["WithTracer.swift"]
  WT --> TP["TracerProtocol.swift"]
  TP --> SP["SpanProtocol.swift"]
  TP --> SYS["InstrumentationSystem.swift"]
  SYS --> MUX["MultiplexInstrument.swift"]
  MEM["InMemoryTracer.swift"] --> TP
```

## Essayer
Aucune commande documentée dans le README, qui renvoie à la documentation de référence.

## Coût et pièges
Gratuit. Besoin d'un projet Swift, et d'un backend tiers comme swift-otel avec un collecteur pour voir les traces.

## Ce que ce n'est pas
Ce n'est pas un backend ni un exportateur : seule, l'API ne collecte rien.

## Alternatives
Aucune nommée : swift-otel complète l'API, il ne la remplace pas.

## Pour toi
Ignorer, sauf service en Swift, car en MLOps l'instrumentation OpenTelemetry se fait surtout dans d'autres langages.

