---
schema: 1
depot: wezterm/wezterm
source_readme_sha: 90e3f8bc5e19bbf7
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, matière insuffisante]
verdict: surveiller
---

# wezterm/wezterm

> **Terminal** multiplateforme accéléré par GPU, avec multiplexeur intégré, écrit en Rust.

## Le problème
Garder des sessions distantes et des panneaux sans outil supplémentaire est malcommode.

## Ce que ça fait vraiment
D'après le code : émulation de terminal, onglets et panneaux, domaines SSH et tmux.
Un démon de multiplexage maintient des sessions, y compris à distance par TLS.
La configuration est en Lua.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["wezterm CLI"] --> CL["client.rs"]
  GUI["frontend.rs"] --> CL
  CL --> M["mux/lib.rs"]
  M --> P["pty/lib.rs"]
  P --> T["terminal.rs"]
  GUI --> W["webgpu.rs"]
```

## Essayer
Aucune commande documentée dans le README : voir wezterm.org/installation.

## Coût et pièges
Gratuit. Projet sur temps libre ; 1 983 issues ouvertes.

## Ce que ce n'est pas
Pas un shell ni un environnement de développement.
Le README ne liste aucune fonction.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À essayer si tu vis en SSH sur des machines GPU et veux un terminal configurable avec sessions persistantes.

