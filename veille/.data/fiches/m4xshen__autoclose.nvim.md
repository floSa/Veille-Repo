---
schema: 1
depot: m4xshen/autoclose.nvim
source_readme_sha: 4f41b022c323a0f9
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

# m4xshen/autoclose.nvim

> **Plugin Neovim** minimaliste en Lua qui ferme automatiquement parenthèses et guillemets.

## Le problème
Taper les caractères fermants à la main est répétitif.
Les plugins plus complets font parfois trop.

## Ce que ça fait vraiment
Il ferme, supprime et échappe les paires, et indente à l'intérieur.
Il fonctionne en insertion et, pour la plupart des fonctions, en ligne de commande.
Paires et types de fichiers exclus sont configurables.

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md"] --> L["lua/autoclose.lua"]
  D["doc/autoclose.nvim.txt"] --> L
  S["stylua.toml"] --> L
  E[".editorconfig"] --> L
```

## Essayer
```lua
use 'm4xshen/autoclose.nvim'
require("autoclose").setup()
```

## Coût et pièges
Gratuit, MIT, Neovim 0.7 ou plus.
Désactivé par défaut pour le type `text`.

## Ce que ce n'est pas
Ni analyse treesitter ni « fast wrap ».
Ce n'est pas un remplacement complet de nvim-autopairs.

## Alternatives
- nvim-autopairs : plus de fonctions.
- ultimate-autopair.nvim : plus de fonctions, dont la vérification de paires.

## Pour toi
À ignorer sauf si tu codes sous Neovim : confort d'éditeur, sans enjeu data.

