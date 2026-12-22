---
schema: 1
depot: alexghergh/nvim-tmux-navigation
source_readme_sha: 71838c084399d0fb
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# alexghergh/nvim-tmux-navigation

> **Plugin Neovim** pour passer entre splits et panes tmux avec les mêmes raccourcis.

## Le problème
Neovim dans tmux impose deux jeux de touches selon qu'on change de split ou de pane. On se trompe sans cesse.

## Ce que ça fait vraiment
Réécriture en Lua de Vim Tmux Navigator : `init.lua` tente le déplacement dans Neovim, puis envoie `select-pane` à tmux au bord de la fenêtre. Une option bloque la navigation tmux quand le pane est zoomé.

## Comment c'est branché
```mermaid
flowchart TD
  conf["tmux.conf"] --> init["init.lua"]
  init --> split["Split Neovim voisin"]
  init --> util["tmux_util.lua"]
  util --> pane["Pane tmux voisin"]
```

## Essayer
```vim
Plug 'alexghergh/nvim-tmux-navigation'
```

## Coût et pièges
Neovim 0.7.0 et tmux 3.2a ou plus récents, avec des lignes à ajouter dans `~/.tmux.conf`. La détection échoue dans les shells Poetry.

## Ce que ce n'est pas
Il n'enregistre pas les fichiers au changement de pane et ne fonctionne pas avec tmate.

## Alternatives
christoomey/vim-tmux-navigator : à préférer pour la sauvegarde au changement ou tmate.

## Pour toi
À ignorer pour la veille métier : confort d'éditeur, et l'incompatibilité avec les shells Poetry gêne un usage Python.

