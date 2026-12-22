---
schema: 1
depot: mrcjkb/rustaceanvim
source_readme_sha: 325791290856dea1
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# mrcjkb/rustaceanvim

> Plugin Neovim qui ajoute les fonctions propres à rust-analyzer, pour développeurs Rust.

## Le problème
Le client LSP standard ne propose que les fonctions communes et ignore les extensions de rust-analyzer.

## Ce que ça fait vraiment
Il configure rust-analyzer sans appel à `setup`.
Il lance exécutables, tests et débogage, déplie les macros et explique les erreurs.
Il affiche graphe de crates, HIR et MIR, et fournit un adaptateur neotest.

## Comment c'est branché
```mermaid
flowchart TD
  ft["ftplugin/rust.lua"] --> init["init.lua"]
  init --> cfg["config/internal.lua"]
  init --> lsp["lsp/init.lua"]
  lsp --> cmd["commands/"]
  cmd --> run["runnables.lua"]
  run --> dap["dap.lua"]
```

## Essayer
```bash
nvim -u minimal.lua
```
Installation dans l'éditeur : `:Rocks install rustaceanvim`.

## Coût et pièges
Neovim 0.12 et rust-analyzer requis ; ne pas configurer en parallèle rust_analyzer via lspconfig.

## Ce que ce n'est pas
Pas un moteur de complétion.
Inutile à un débutant, selon le README.

## Alternatives
- vxpm/ferris.nvim : pour configurer soi-même le client LSP.
- nvim-lspconfig : suffit pour les fonctions LSP de base.

## Pour toi
À ignorer sauf si tu écris du Rust dans Neovim : c'est un réglage d'éditeur, pas un outil data.

