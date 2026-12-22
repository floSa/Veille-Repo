---
schema: 1
depot: mikesmithgh/kitty-scrollback.nvim
source_readme_sha: 8a2b32095c0ec368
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

# mikesmithgh/kitty-scrollback.nvim

> **Plugin Neovim** qui ouvre l'historique du terminal Kitty pour chercher, copier et relancer.

## Le problème
Retrouver et réutiliser une sortie ancienne dans un terminal se fait mal à la souris.

## Ce que ça fait vraiment
Un raccourci ouvre l'historique dans Neovim. On sélectionne, copie, colle ou exécute dans Kitty, éventuellement après retouche dans une fenêtre flottante. La ligne de commande en cours peut aussi être éditée sous bash, fish ou zsh.

## Comment c'est branché
```mermaid
flowchart TD
  PK["kitty_scrollback_nvim.py"] --> LA["launch.lua"]
  LA --> KC["kitty_commands.lua"]
  LA --> IN["init.lua"]
  IN --> CF["configs"]
  IN --> WI["windows.lua"]
  IN --> KM["keymaps.lua"]
```

## Essayer
```bash
sh -c "$(curl -s https://raw.githubusercontent.com/mikesmithgh/kitty-scrollback.nvim/main/scripts/mini.sh)"
nvim --headless +'KittyScrollbackGenerateKittens'
nvim +'KittyScrollbackCheckHealth'
```

## Coût et pièges
Neovim 0.10 et Kitty 0.43 minimum. Il faut activer le contrôle à distance de Kitty, à limiter avec `socket-only`. Lire le script avant de l'exécuter depuis le web.

## Ce que ce n'est pas
Inutile hors de Kitty. La prise en charge de tmux a été retirée en version 9.

## Alternatives
Une section Alternatives existe dans le README mais n'est pas reproduite ici.

## Pour toi
À surveiller, ou à adopter si vous travaillez déjà avec Kitty et Neovim, pour relire les longs journaux d'entraînement.

