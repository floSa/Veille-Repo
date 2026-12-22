---
schema: 1
depot: LazyVim/LazyVim
source_readme_sha: ef87e6e2f7c9cb17
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# LazyVim/LazyVim

> **Configuration Neovim** prête à l'emploi et modifiable, pour développeurs travaillant au terminal.

## Le problème
Construire une configuration Neovim de zéro prend des heures.
Les distributions figées sont difficiles à adapter.

## Ce que ça fait vraiment
Charge options, raccourcis et autocommandes par défaut, puis les plugins via lazy.nvim.
Apporte édition, LSP, Treesitter, formatage, lint et interface.
Des extras ajoutent IA, langages, débogage et tests.
Les fichiers utilisateur se chargent ensuite et peuvent tout surcharger.

## Comment c'est branché
```mermaid
flowchart TD
  I["init.lua"] --> C["config/init.lua"]
  C --> O["options.lua"]
  C --> S["plugins/init.lua"]
  S --> L["lazy.nvim"]
  L --> E["editor.lua"]
  L --> X["extras"]
```

## Essayer
```bash
git clone https://github.com/LazyVim/starter ~/.config/nvim
rm -rf ~/.config/nvim/.git
nvim
```

## Coût et pièges
Neovim 0.11.2 ou plus avec LuaJIT, Git 2.19 et un compilateur C.
Sauvegarder l'ancienne configuration avant de cloner.

## Ce que ce n'est pas
Pas un éditeur à part : une couche sur Neovim.
L'apprentissage des raccourcis reste à faire.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf si tu veux travailler dans Neovim : c'est une affaire d'éditeur, pas de pratique data.

