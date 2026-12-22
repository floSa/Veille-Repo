---
schema: 1
depot: folke/tokyonight.nvim
source_readme_sha: 0fae5ac88834668e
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

# folke/tokyonight.nvim

> **Thème clair et sombre pour Neovim, avec déclinaisons pour terminaux et autres outils.**

## Le problème
Harmoniser les couleurs de l'éditeur, de ses greffons et du terminal à la main est fastidieux.

## Ce que ça fait vraiment
Propose quatre styles (storm, moon, night, day), colore de nombreux greffons Neovim et fournit des fichiers pour Kitty, Alacritty, Tmux, Fish, Yazi et d'autres. Couleurs et surlignages se redéfinissent par fonctions Lua.

## Comment c'est branché
```mermaid
flowchart TD
  cfg["config.lua"] --> colors["colors/init.lua"]
  colors --> groups["groups/*.lua"]
  util["util.lua"] --> groups
  extra["extra/init.lua"] --> out["extras/"]
  colors --> extra
```

## Essayer
```vim
colorscheme tokyonight
colorscheme tokyonight-night
```

## Coût et pièges
Neovim 0.8.0 au minimum. La configuration doit précéder l'appel à `colorscheme`.

## Ce que ce n'est pas
Pas un greffon fonctionnel : uniquement des couleurs. Le thème vient d'un thème VS Code qu'il porte.

## Alternatives
- enkia/tokyo-night-vscode-theme : la version d'origine pour VS Code.

## Pour toi
Affaire de goût, sans enjeu technique : à ignorer en veille, à installer si tu vis dans Neovim.

