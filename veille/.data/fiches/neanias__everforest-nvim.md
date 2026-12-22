---
schema: 1
depot: neanias/everforest-nvim
source_readme_sha: 2546dd822dc32d97
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# neanias/everforest-nvim

> **Thème de couleurs** Everforest réécrit en Lua pour Neovim, avec variantes claires et sombres.

## Le problème
Le thème Everforest d'origine n'est pas écrit en Lua pour les configurations Neovim modernes.

## Ce que ça fait vraiment
Applique trois duretés de fond en clair ou sombre, avec support Treesitter, LSP, terminal et lualine.
Les couleurs et groupes de surbrillance sont surchargeables.

## Comment c'est branché
```mermaid
flowchart TD
  CS["colors/everforest.lua"] --> IN["init.lua"]
  IN --> CO["colours.lua"]
  IN --> HI["highlights.lua"]
  HI --> CU["colour_utility.lua"]
  IN -.-> LL["lualine/themes/everforest.lua"]
```

## Essayer
Aucune commande shell : on l'ajoute avec `vim.pack` ou lazy.nvim, puis `colorscheme everforest`.

## Coût et pièges
Gratuit. Surcharger un groupe remplace le style par défaut : répéter les couleurs conservées.

## Ce que ce n'est pas
Pas un portage complet des options de l'original.

## Alternatives
- everforest : le thème d'origine, plus riche en options.

## Pour toi
Ignorer : question de goût d'éditeur, sans apport pour ton travail.

