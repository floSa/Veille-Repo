---
schema: 1
depot: nvim-lua/kickstart.nvim
source_readme_sha: 0825b6f10a07121b
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# nvim-lua/kickstart.nvim

> **Configuration** de départ pour Neovim, en un seul fichier commenté, à copier et modifier.

## Le problème
Partir d'un Neovim vierge ou d'une distribution opaque laisse sans repères pour sa propre configuration.

## Ce que ça fait vraiment
Un `init.lua` documenté installe ses greffons via `vim.pack`.
Des greffons facultatifs couvrent débogage, lint, Git, arborescence et indentation.
Il vise seulement les dernières versions stable et nightly de Neovim.
Le README détaille les dépendances par système.

## Comment c'est branché
```mermaid
flowchart TD
  N["Neovim"] --> I["init.lua"]
  I --> P["vim.pack"]
  P --> D["debug.lua"]
  P --> G["gitsigns.lua"]
  I --> H["health.lua"]
  I --> C["lua/custom/plugins"]
```

## Essayer
```bash
git clone https://github.com/nvim-lua/kickstart.nvim.git "${XDG_CONFIG_HOME:-$HOME/.config}"/nvim
nvim
```

## Coût et pièges
Gratuit, MIT. Il faut git, make, unzip, gcc, ripgrep, fd et tree-sitter.
Sauvegarde toute configuration existante avant de cloner.

## Ce que ce n'est pas
Pas une distribution maintenue pour toi : tu deviens responsable de ta copie.
Le README conseille d'en faire un modèle ou un fork.

## Alternatives
- kickstart-modular.nvim : même contenu réparti sur plusieurs fichiers.

## Pour toi
Bon départ si tu veux éditer en SSH sur des machines d'entraînement avec Neovim ; inutile si VS Code te convient.

