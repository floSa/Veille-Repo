---
schema: 1
depot: folke/flash.nvim
source_readme_sha: 9b375a9d6788d7c3
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# folke/flash.nvim

> **Plugin Neovim de navigation par étiquettes** pour sauter vite à n'importe quelle position du code.

## Le problème
Atteindre un point précis de l'écran demande beaucoup de frappes avec les mouvements standards.

## Ce que ça fait vraiment
Ajoute des étiquettes pendant la recherche `/` et `?`.
Enrichit `f`, `t`, `F`, `T` et propose un mode saut autonome.
Sélectionne des nœuds Treesitter.
Permet des actions à distance, multi-fenêtres et répétables.

## Comment c'est branché
```mermaid
flowchart TD
  INIT["init.lua"] --> CFG["config.lua"]
  INIT --> ST["state.lua"]
  ST --> SI["search/init.lua"]
  ST --> LAB["labeler.lua"]
  LAB --> JUMP["jump.lua"]
  TS["plugins/treesitter.lua"] --> ST
```

## Essayer
Aucune commande shell : déclarer le plugin avec lazy.nvim.
```lua
{ "folke/flash.nvim", event = "VeryLazy", opts = {} }
```

## Coût et pièges
Neovim 0.8 minimum compilé avec LuaJIT.
Définir les raccourcis avec `:lua` casse la répétition par point.

## Ce que ce n'est pas
Pas un moteur de recherche de fichiers.
La recherche avec étiquettes est désactivée par défaut.

## Alternatives
- leap.nvim : autre plugin de saut listé dans le README.
- hop.nvim : saut par mots.
- vim-sneak : saut par paire de caractères.

## Pour toi
À surveiller : gain réel seulement si tu codes dans Neovim.

