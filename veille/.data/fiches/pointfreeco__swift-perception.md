---
schema: 1
depot: pointfreeco/swift-perception
source_readme_sha: e1718b09518fd1db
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

# pointfreeco/swift-perception

> **Rétroportage des outils d'observation de Swift vers d'anciennes versions des systèmes Apple.**

## Le problème
`@Observable` n'est pas disponible si l'on doit encore prendre en charge d'anciens systèmes Apple.

## Ce que ça fait vraiment
La macro `@Perceptible` remplace `@Observable` jusqu'à iOS 13 et macOS 10.15.
La vue doit être enveloppée dans `WithPerceptionTracking`, sinon un avertissement s'affiche à l'exécution.
`Bindable`, `Environment` et la séquence `Perceptions` sont aussi rétroportés.

## Comment c'est branché
```mermaid
flowchart TD
  MAC["Perception/Macros.swift"] --> PM["PerceptibleMacro.swift"]
  EXP["Perception/Exports.swift"] --> PER["Perceptible.swift"]
  PER --> REG["PerceptionRegistrar.swift"]
  REG --> TRK["PerceptionTracking.swift"]
  WPT["WithPerceptionTracking.swift"] --> TRK
  BND["Bindable.swift"] --> PER
```

## Essayer
Aucune commande documentée dans le README. Usage :
```bash
# @Perceptible class FeatureModel { var count = 0 }
```

## Coût et pièges
Gratuit. Oublier `WithPerceptionTracking` empêche la mise à jour de la vue.

## Ce que ce n'est pas
Ce n'est pas utile si la cible minimale dispose déjà de l'observation native. Ce n'est pas un cadre d'architecture.

## Alternatives
Aucune alternative nommée dans le README, hors les outils officiels de Swift.

## Pour toi
Ignorer, car c'est un outil de compatibilité pour applications Apple, hors du champ data ou IA.

