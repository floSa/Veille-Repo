---
schema: 1
depot: microsoft/windows-rs
source_readme_sha: 8b92d276b29ebc0a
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

# microsoft/windows-rs

> **Crates Rust** officielles de Microsoft pour appeler les API Windows, du COM à l'interface.

## Le problème
Appeler Win32, WinRT ou COM depuis Rust oblige à écrire à la main des déclarations risquées.
La gestion des erreurs et des chaînes Windows demande aussi du code répétitif.

## Ce que ça fait vraiment
Des crates ciblées couvrent registre, services, pool de threads, fenêtres, 2D, texte et WebView2.
`windows` et `windows-sys` fournissent des liaisons pré-générées, activées par des features.
`windows-bindgen` génère des liaisons propres à un projet à partir de métadonnées.
Les métadonnées `.rdl` (Win32, WinRT, WDK) alimentent les générateurs du dépôt.

## Comment c'est branché
```mermaid
flowchart TD
  W32["metadata/win32"] --> RDL["metadata/metadata.rdl"]
  WRT["metadata/winrt"] --> RDL
  WDK["metadata/wdk"] --> RDL
  RDL --> T["crates/tools"]
  T --> L["crates/libs"]
  L --> S["crates/samples"]
  L --> TE["crates/tests"]
```

## Essayer
Aucune commande documentée dans ce README : chaque crate a le sien, avec sa mise en place et un exemple.

## Coût et pièges
Gratuit ; il faut une chaîne Rust et une cible Windows. Les liaisons complètes exigent de choisir les features.
Les crates `windows-implement` et `windows-interface` ne sont pas à utiliser directement.

## Ce que ce n'est pas
Pas un framework portable : tout vise Windows.
`windows-sys` est brut, sans enveloppe sûre autour des appels.

## Alternatives
Aucune alternative externe nommée dans le README.

## Pour toi
À ignorer sauf si tu dois livrer un outil natif Windows en Rust, ce qui sort du travail data et MLOps courant.

