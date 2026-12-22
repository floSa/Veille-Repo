---
schema: 1
depot: devlooped/moq
source_readme_sha: 88049bfd801eb287
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# devlooped/moq

> **Bibliothèque de mocks** pour les tests .NET, ici dans sa future version 5.

## Le problème
Tester une classe qui dépend d'interfaces oblige à écrire à la main des doublures, longues à maintenir.

## Ce que ça fait vraiment
Crée des mocks configurables avec `Returns` et `Throws`, vérifie les appels avec `Verify`, gère `ref` et `out` et les interfaces multiples. Les mocks sont compilés dans le projet ou créés par proxy dynamique. Des analyseurs Roslyn génèrent les setups typés (C# 14 et plus).

## Comment c'est branché
```mermaid
flowchart TD
  API["Verify.cs et ReturnsExtension.cs"] --> RT["DefaultMockRuntime.cs"]
  PK["Moq.Package/Mock.cs"] --> RT
  RT --> PIP["MockBehaviorPipeline.cs"]
  CG["CompiledProxy/MockGenerator.cs"] --> RT
  DP["DynamicMockFactory.cs"] --> RT
  SG["MockSetupGenerator.cs"] --> SU["MockSetup.cs"]
```

## Essayer
Aucune commande d'installation dans le README, qui donne seulement un flux CI de paquets : `https://pkg.kzu.app/index.json`.

## Coût et pièges
Gratuit. Le besoin réel est .NET. La branche contient la v5 à venir ; la v4.x stable est sur la branche `v4`, avec sa propre source et licence.

## Ce que ce n'est pas
Ce n'est pas la version stable utilisée aujourd'hui. L'API montrée diffère de Moq 4.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Sans intérêt pour un travail Python data ; seulement si tu testes du C#, et alors en v4.

