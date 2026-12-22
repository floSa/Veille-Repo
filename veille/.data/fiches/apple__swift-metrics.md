---
schema: 1
depot: apple/swift-metrics
source_readme_sha: 362417c4f92d82bf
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

# apple/swift-metrics

> **API standard de métriques pour applications et bibliothèques Swift, indépendante du backend.**

## Le problème
Chaque bibliothèque serveur émet ses métriques à sa façon, et l'application ne peut pas les réunir dans un même outil.

## Ce que ça fait vraiment
Définit compteurs, jauges, compteurs de valeurs, enregistreurs et minuteurs.
L'application choisit un backend (Prometheus, StatsD, OpenTelemetry) avec `MetricsSystem.bootstrap`.
Permet de renommer ou d'enrichir les métriques, et de les vérifier en test avec `MetricsTestKit`.

## Comment c'est branché
```mermaid
flowchart TD
  MET["Metrics/Metrics.swift"] --> CM["CoreMetrics/Metrics.swift"]
  CM --> MF["MappingMetricsFactory.swift"]
  CM --> WF["WithMetricsFactory.swift"]
  TM["TestMetrics.swift"] --> CM
  CT["CoreMetricsTests.swift"] --> CM
```

## Essayer
Aucune commande documentée. Dépendance à ajouter à `Package.swift` :
```bash
# .package(url: "https://github.com/apple/swift-metrics.git", "1.0.0" ..< "3.0.0")
```

## Coût et pièges
Gratuit, projet Swift requis. Créer une métrique à chaque requête fait exploser la cardinalité et la mémoire.

## Ce que ce n'est pas
Ce n'est pas un système de supervision : sans backend, rien n'est collecté ni stocké. Les bibliothèques ne doivent pas choisir le backend.

## Alternatives
Aucune alternative nommée dans le README ; les bibliothèques citées sont des backends, pas des remplaçants.

## Pour toi
Ignorer, car ce n'est utile que pour un service écrit en Swift, rare en data ou MLOps.

