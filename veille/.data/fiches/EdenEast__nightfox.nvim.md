---
schema: 1
depot: EdenEast/nightfox.nvim
source_readme_sha: 14a8cf49e23d0b9a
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

# EdenEast/nightfox.nvim

> Thème de couleurs configurable pour Vim et Neovim, avec sept variantes.

## Le problème
Avoir des couleurs cohérentes entre éditeur, plugins et terminaux.

## Ce que ça fait vraiment
Sept palettes, surcharge des couleurs et groupes, mode daltonien.
La configuration est compilée en cache pour accélérer le démarrage.
Exporte les couleurs vers alacritty, kitty, tmux, wezterm et autres.

## Comment c'est branché
```mermaid
flowchart TD
  CO["colors/nightfox.vim"] --> IN["init.lua"]
  IN --> CF["config.lua"]
  IN --> PA["palette"]
  PA --> SP["spec.lua"]
  SP --> GR["group"]
  GR --> CM["compiler.lua"]
  PA --> EX["extra"]
```

## Essayer
```vim
Plug 'EdenEast/nightfox.nvim'
colorscheme nightfox
```

## Coût et pièges
Gratuit, MIT. Neovim 0.8 ou Vim 9 avec Lua, terminal true color requis.

## Ce que ce n'est pas
Pas une configuration d'éditeur.
Pas utilisable avec le Terminal par défaut de macOS.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : choix esthétique, aucun effet sur ton travail.

