---
schema: 1
depot: apple/swift-certificates
source_readme_sha: f2ad496e3ec08ea5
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

# apple/swift-certificates

> **Bibliothèque Swift pour créer, lire et vérifier des certificats X.509.**

## Le problème
Vérifier l'identité d'un pair ou parler à une autorité de certification demande de manipuler un format complexe.

## Ce que ça fait vraiment
Sérialise, désérialise et crée des certificats X.509, avec un vérificateur par défaut et des politiques intégrées. Se compile avec SwiftPM ou CMake ; des benchmarks à seuils suivent les performances.

## Comment c'est branché
```mermaid
flowchart TD
  PKG["Package.swift"] --> X["Sources/X509"]
  CM["CMakeLists.txt"] --> X
  X --> INT["_CertificateInternals"]
  TEST["Tests/X509Tests"] --> X
  BENCH["Benchmarks"] --> X
  THR["Thresholds"] --> BENCH
```

## Essayer
```bash
cd Benchmarks
swift package benchmark
```

## Coût et pièges
Gratuit, pour un projet Swift. Les benchmarks demandent la bibliothèque jemalloc.

## Ce que ce n'est pas
Ce n'est pas une autorité de certification ni une implémentation de TLS.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, car c'est une brique de sécurité pour Swift, inutile dans un flux Python.

