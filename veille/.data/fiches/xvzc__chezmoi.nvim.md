---
schema: 1
depot: xvzc/chezmoi.nvim
source_readme_sha: ca3bfb5b6a3f2390
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# xvzc/chezmoi.nvim

> **Plugin Neovim qui édite les fichiers gérés par chezmoi et applique les changements.**

## Le problème
Après édition d'un dotfile géré, il faut penser à lancer `chezmoi apply`.
La commande externe gère mal plusieurs fichiers à la fois.

## Ce que ça fait vraiment
Édite avec les fonctions natives de Neovim et applique à la sauvegarde en mode surveillance.
Liste les fichiers gérés via Telescope, mini.pick, snacks ou fzf-lua.
Motifs d'exclusion et notifications configurables.

## Comment c'est branché
```mermaid
flowchart TD
  PL["plugin/chezmoi.lua"] --> INIT["lua/chezmoi/init.lua"]
  INIT --> CMD["commands/init.lua"]
  CMD --> ED["commands/__edit.lua"]
  CMD --> LS["commands/__list.lua"]
  ED --> AP["commands/__apply.lua"]
  LS --> PICK["pick.lua"]
```

## Essayer
```bash
nvim
# :ChezmoiEdit ~/.zshrc --watch
# :ChezmoiList --include=files
```

## Coût et pièges
Gratuit. Il faut Neovim 0.9 au moins, plenary.nvim et chezmoi.

## Ce que ce n'est pas
Ce n'est pas un remplacement de chezmoi.
Il ne sert qu'à l'édition depuis Neovim.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf si tu utilises à la fois Neovim et chezmoi : confort de configuration, rien de métier.

