---
schema: 1
depot: catppuccin/nvim
source_readme_sha: 784899a1bc04e592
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

# catppuccin/nvim

> **Thème de couleurs pour Neovim en quatre variantes, avec intégrations de nombreux plugins.**

## Le problème
Les plugins Neovim affichent des couleurs disparates quand le thème ne les couvre pas.

## Ce que ça fait vraiment
Propose les saveurs Latte, Frappé, Macchiato et Mocha, avec surcharges de couleurs.
Colore LSP, treesitter et les plugins détectés automatiquement.
Compile la configuration en cache pour accélérer le démarrage.

## Comment c'est branché
```mermaid
flowchart TD
  col["colors/catppuccin.lua"] --> init["init.lua"]
  init --> pal["palettes"]
  init --> map["mapper.lua"]
  map --> syn["syntax.lua"]
  map --> integ["integrations"]
  map --> comp["compiler.lua"]
  comp --> hl["highlighter.lua"]
```

## Essayer
```lua
vim.pack.add { { src = "https://github.com/catppuccin/nvim", name = "catppuccin" } }
vim.cmd.colorscheme "catppuccin-nvim"
```

## Coût et pièges
Gratuit sous MIT. Neovim 0.8 au minimum et un terminal en couleurs 24 bits.

## Ce que ce n'est pas
Pas un thème pour Vim classique ni une configuration Neovim complète.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Affaire de goût : à prendre si tu codes sous Neovim, sans effet sur ton travail data.

