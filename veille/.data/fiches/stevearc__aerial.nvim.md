---
schema: 1
depot: stevearc/aerial.nvim
source_readme_sha: e04efbe4de430839
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# stevearc/aerial.nvim

> Plugin Neovim affichant le plan du code pour parcourir et sauter entre symboles.

## Le problème
Se repérer dans un long fichier sans vue d'ensemble des fonctions et classes est pénible.

## Ce que ça fait vraiment
Extrait les symboles par treesitter, LSP ou markdown et les affiche dans une fenêtre latérale ou flottante.
Intègre Telescope, fzf, fzf-lua, Snacks et Lualine.
Désactivé sur les très gros fichiers (10 000 lignes ou 2 Mo).

## Comment c'est branché
```mermaid
flowchart TD
  BI["backends/init.lua"] --> TS["treesitter"]
  BI --> LSP["lsp"]
  TS --> Q["queries/*.scm"]
  BI --> D["data.lua"]
  D --> T["tree.lua"]
  T --> R["render.lua"]
  R --> W["window.lua"]
```

## Essayer
```bash
git clone --depth=1 https://github.com/stevearc/aerial.nvim.git \
  "${XDG_DATA_HOME:-$HOME/.local/share}"/nvim/site/pack/aerial/start/aerial.nvim
```

## Coût et pièges
Neovim 0.11 ou plus, avec parseurs treesitter ou LSP. Appeler `aerial.setup()`.

## Ce que ce n'est pas
Pas un explorateur de fichiers ni un analyseur de code.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller si tu codes sous Neovim ; sinon sans objet.

