---
schema: 1
depot: navarasu/onedark.nvim
source_readme_sha: cebd0449a676a0bc
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# navarasu/onedark.nvim

> **Thème de couleurs** Neovim inspiré d'Atom One Dark et One Light, en Lua.

## Le problème
Les thèmes anciens ignorent les captures Treesitter et les jetons sémantiques LSP, d'où une coloration pauvre.

## Ce que ça fait vraiment
Propose des variantes sombres et claires, des surbrillances adaptées à plusieurs extensions et une bascule de style par raccourci. Couleurs, styles de code et groupes sont surchargeables. Un script exporte la palette vers kitty, alacritty, tmux et wezterm.

## Comment c'est branché
```mermaid
flowchart TD
  A["colors/onedark.lua"] --> B["init.lua"]
  B --> C["colors.lua"]
  C --> D["palette.lua"]
  B --> E["highlights.lua"]
  B --> F["terminal.lua"]
  G["scripts/extras.lua"] --> H["extras kitty, tmux"]
```

## Essayer
Aucune commande shell. Dans la configuration Neovim, ajouter le dépôt `navarasu/onedark.nvim` avec son gestionnaire d'extensions, puis :
```bash
require('onedark').setup { style = 'darker' }
require('onedark').load()
```

## Coût et pièges
Neovim 0.9 ou plus ; pour 0.5 à 0.8, épingler la version `v0.1.0`. En Vimscript, les booléens s'écrivent `v:true` et `v:false`.

## Ce que ce n'est pas
Pas un thème pour Vim classique, et pas une configuration complète d'éditeur. Il ne change que les couleurs.

## Alternatives
- joshdick/onedark.vim : pour Vim ou un Neovim antérieur à 0.5.

## Pour toi
À ignorer : choix purement esthétique, sans effet sur un travail data.

