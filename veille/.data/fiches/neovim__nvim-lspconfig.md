---
schema: 1
depot: neovim/nvim-lspconfig
source_readme_sha: 6a26c6740eb3992c
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# neovim/nvim-lspconfig

> **Configurations prêtes de serveurs de langage pour le client LSP intégré à Neovim.**

## Le problème
Chaque serveur de langage demande sa commande, ses types de fichiers et ses marqueurs de racine.

## Ce que ça fait vraiment
Range une configuration par serveur dans `lsp/`, que `vim.lsp.config` trouve et fusionne avec les vôtres. `vim.lsp.enable` active un serveur. Des scripts génèrent la documentation et les annotations de types Lua.

## Comment c'est branché
```mermaid
flowchart TD
  LSP["lsp/*.lua"] --> DG["scripts/docgen.lua"]
  DG --> DC["doc/configs.md"]
  LSP --> GA["scripts/gen_annotations.lua"]
  ENTRY["lua/lspconfig.lua"] --> LUA["lua/lspconfig déprécié"]
  PLG["plugin/lspconfig.lua"] --> ENTRY
```

## Essayer
```bash
git clone https://github.com/neovim/nvim-lspconfig ~/.config/nvim/pack/nvim/start/nvim-lspconfig
npm i -g pyright
nvim main.py
```

## Coût et pièges
Exige Neovim 0.11.3 ou plus ; les serveurs s'installent à part. L'ancien `require('lspconfig')` est déprécié et finira en erreur.

## Ce que ce n'est pas
Ce n'est ni le client LSP, qui est dans Neovim, ni un installateur de serveurs. Les bugs LSP se signalent au cœur de Neovim.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Indispensable seulement si tu codes dans Neovim ; il évite alors d'écrire la configuration de pyright et autres.

