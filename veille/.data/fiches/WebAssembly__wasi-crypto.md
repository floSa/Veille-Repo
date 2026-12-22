---
schema: 1
depot: WebAssembly/wasi-crypto
source_readme_sha: 072404741f43310c
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# WebAssembly/wasi-crypto

> **Spécification des API de cryptographie pour WebAssembly hors navigateur (WASI).**

## Le problème
Les modules WebAssembly n'ont pas d'accès standard aux primitives cryptographiques de l'hôte.

## Ce que ça fait vraiment
Définit les interfaces communes, symétriques, de signature et d'échange de clés.
WASI Preview 1 (WITX 0.10) est stable ; l'API WIT visant WASI 0.2 évolue encore.
Des implémentations tierces existent (Wasmedge, adaptateur Wasmtime).

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md"] --> G["HighLevelGoals.md"]
  R --> S["design/security.md"]
  W["wit/world.wit"] --> C["crypto_common.wit"]
  W --> SY["crypto_symmetric.wit"]
  W --> SI["crypto_signatures.wit"]
  M["witx-0.10/Makefile"] --> X["wasi_ephemeral_crypto.witx"]
```

## Essayer
Aucune commande documentée : c'est une spécification.

## Coût et pièges
Gratuit ; licence à vérifier.
Il faut un runtime qui l'implémente.

## Ce que ce n'est pas
Pas une bibliothèque de chiffrement prête à l'emploi.
La mention « production ready » ne vaut que pour l'ancienne Preview 1, pas pour le WIT actuel.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : norme de bas niveau, pertinente seulement si tu déploies de l'inférence en WebAssembly avec signature ou chiffrement.

