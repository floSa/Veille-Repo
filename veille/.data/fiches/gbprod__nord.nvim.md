---
schema: 1
depot: gbprod/nord.nvim
source_readme_sha: 47501ae4e64c778a
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# gbprod/nord.nvim

> **Thème Neovim à la palette Nord, proche des thèmes officiels Vim et VS Code.**

## Le problème
Les portages existants s'éloignaient de l'original et demandaient trop de réglages à l'auteur.

## Ce que ça fait vraiment
Colore la syntaxe, Treesitter, LSP, le terminal et lualine avec la palette Nord. `setup` permet la transparence, les styles, la surcharge des couleurs et un mode daltonien. Des intégrations couvrent bufferline, glance et toggleterm.

## Comment c'est branché
```mermaid
flowchart TD
  CO["colors/nord.lua"] --> INIT["lua/nord/init.lua"]
  INIT --> CFG["config.lua"]
  CFG --> DEF["defaults.lua"]
  INIT --> PAL["colors.lua"]
  PAL --> SYN["syntax.lua"]
  PAL --> PLUG["lua/nord/plugins"]
```

## Essayer
Aucune commande shell documentée : on déclare `gbprod/nord.nvim` dans lazy, puis dans Neovim `colorscheme nord`.

## Coût et pièges
Neovim 0.8 ou plus. La configuration doit précéder le chargement du thème.

## Ce que ce n'est pas
Ce n'est pas un thème officiel du projet Nord. La simulation de daltonisme n'est pas implémentée.

## Alternatives
- shaunsingh/nord.nvim : autre portage, jugé plus éloigné de l'original.
- folke/tokyonight.nvim : autre palette, source d'inspiration du code.

## Pour toi
Ignorer, sauf si tu utilises Neovim et aimes Nord, car c'est un choix esthétique sans effet sur ton travail.

