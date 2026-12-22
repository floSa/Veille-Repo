---
schema: 1
depot: folke/noice.nvim
source_readme_sha: 1aba52e352fc1d13
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# folke/noice.nvim

> **Extension Neovim** qui remplace l'interface des messages, de la ligne de commande et du menu de complétion.

## Le problème
Les messages Neovim disparaissent ou bloquent l'écran avec l'invite « more », et la ligne de commande reste rudimentaire.

## Ce que ça fait vraiment
Route les messages selon des filtres vers des vues configurables : popup, split, notification, texte virtuel. Offre une ligne de commande avec coloration syntaxique, un historique via `:Noice`, des composants de barre d'état et la recherche dans l'historique avec telescope ou fzf-lua.

## Comment c'est branché
```mermaid
flowchart TD
  init["lua/noice/init.lua"] --> ui["lua/noice/ui/"]
  init --> lsp["lua/noice/lsp/"]
  ui --> mgr["message/manager.lua"]
  lsp --> mgr
  mgr --> router["message/router.lua"]
  router --> view["lua/noice/view/"]
  view --> back["view/backend/"]
```

## Essayer
```bash
:checkhealth noice
```
Installation par gestionnaire de plugins (lazy.nvim ou vim-plug), avec `require("noice").setup()`.

## Coût et pièges
Gratuit. Exige Neovim 0.9 ou plus (nightly recommandé) et nui.nvim ; il s'appuie sur l'API expérimentale `vim.ui_attach`.

## Ce que ce n'est pas
Pas stable par construction : l'auteur le qualifie de très expérimental et annonce des problèmes. Ne sert à rien hors de Neovim.

## Alternatives
Aucune nommée comme substitut dans le README.

## Pour toi
À ignorer pour la data et le MLOps : c'est du confort d'éditeur, à considérer seulement si Neovim est ton outil quotidien.

