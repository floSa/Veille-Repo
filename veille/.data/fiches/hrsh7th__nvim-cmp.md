---
schema: 1
depot: hrsh7th/nvim-cmp
source_readme_sha: c14e3c979ae0599c
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# hrsh7th/nvim-cmp

> **Moteur de complétion** en Lua pour Neovim, alimenté par des sources externes.

## Le problème
La complétion native de Neovim est limitée pour combiner LSP, tampon, chemins et extraits.

## Ce que ça fait vraiment
Interroge des sources installées à part, filtre les entrées et les affiche en menu.
Prend en charge la complétion LSP, les raccourcis et le texte fantôme.
Tout se configure en Lua.

## Comment c'est branché
```mermaid
flowchart TD
  PL["plugin/cmp.lua"] --> IN["cmp/init.lua"]
  IN --> CR["cmp/core.lua"]
  CR --> SR["source.lua"]
  SR --> EN["entry.lua"]
  EN --> MT["matcher.lua"]
  CR --> VW["view.lua"]
```

## Essayer
```vim
Plug 'hrsh7th/cmp-nvim-lsp'
Plug 'hrsh7th/nvim-cmp'
```

## Coût et pièges
Besoin réel : Neovim et un moteur d'extraits obligatoire. Surveiller le ticket des changements cassants.

## Ce que ce n'est pas
Pas un assistant de code par IA. Projet de loisir : pas de support garanti.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer sauf si Neovim est ton éditeur : il n'apporte rien au travail data lui-même.

