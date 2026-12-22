---
schema: 1
depot: brenoprata10/nvim-highlight-colors
source_readme_sha: b84936bc72e70b91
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

# brenoprata10/nvim-highlight-colors

> Plugin Neovim qui affiche les couleurs écrites dans le code.

## Le problème
Un code hexadécimal ou `rgb()` ne dit pas à quelle couleur il correspond sans outil externe.

## Ce que ça fait vraiment
Il colore en direct hex, rgb, hsl, variables CSS, noms, ANSI et classes Tailwind, en fond, en texte ou en symbole virtuel. Il s'appuie aussi sur les couleurs du serveur de langage et s'intègre à nvim-cmp et blink.cmp.

## Comment c'est branché
```mermaid
flowchart TD
  INIT["init.lua"] --> BUF["buffer_utils.lua"]
  BUF --> PAT["patterns.lua"]
  PAT --> CONV["converters.lua"]
  PAT --> CSS["named-colors/css.lua"]
  PAT --> TW["named-colors/tailwind.lua"]
```

## Essayer
```lua
vim.opt.termguicolors = true
require('nvim-highlight-colors').setup({})
```

## Coût et pièges
Gratuit, MIT. Nécessite `termguicolors` ; Tailwind est désactivé par défaut.

## Ce que ce n'est pas
Ce n'est pas un sélecteur de couleurs : il affiche, il ne modifie pas.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer hors travail CSS dans Neovim.

