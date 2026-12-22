---
schema: 1
depot: kevinhwang91/nvim-ufo
source_readme_sha: 188bc6e40ab17200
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

# kevinhwang91/nvim-ufo

> **Extension Neovim** de pliage de code plus précis et lisible, pour utilisateurs de Neovim.

## Le problème
Le pliage natif est peu lisible et moins précis que celui des IDE.

## Ce que ça fait vraiment
Demande les zones repliables au LSP, à treesitter ou à l'indentation en repli.
Conserve la coloration des lignes pliées sans bloquer l'éditeur.
Aperçu flottant d'un pli et texte de pli personnalisable.

## Comment c'est branché
```mermaid
flowchart TD
  ufo["lua/ufo.lua"] --> fold["fold/manager.lua"]
  fold --> prov["provider/init.lua"]
  prov --> lsp["provider/lsp"]
  prov --> ts["treesitter.lua"]
  fold --> model["model/foldbuffer.lua"]
  model --> dec["decorator.lua"]
```

## Essayer
```bash
# Lua, avec Packer.nvim :
# use {'kevinhwang91/nvim-ufo', requires = 'kevinhwang91/promise-async'}
# puis require('ufo').setup()
```

## Coût et pièges
Neovim 0.7.2 ou plus et `promise-async`. Il faut un `foldlevel` élevé et remapper `zR` et `zM`.
Avec le LSP natif, déclarer soi-même la capacité foldingRange.

## Ce que ce n'est pas
Pas un serveur LSP ni un parseur.
Rien pour VS Code ou Vim classique.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller si tu codes dans Neovim : un confort réel sur de gros fichiers Python ; sinon sans objet.

