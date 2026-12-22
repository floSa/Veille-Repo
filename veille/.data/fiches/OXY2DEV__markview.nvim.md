---
schema: 1
depot: OXY2DEV/markview.nvim
source_readme_sha: f444bdad79ff3251
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# OXY2DEV/markview.nvim

> **Prévisualisation Markdown, LaTeX, Typst et YAML dans Neovim**, pour qui rédige au terminal.

## Le problème
Lire du Markdown ou des formules brutes dans l'éditeur fatigue, et un navigateur à côté casse le flux.

## Ce que ça fait vraiment
Rend titres, tableaux, blocs, formules et HTML directement dans le tampon.
Mode hybride (éditer et prévisualiser) et vue scindée synchronisée.
S'appuie sur les parseurs tree-sitter.

## Comment c'est branché
```mermaid
flowchart TD
  PL["plugin/markview.lua"] --> MV["lua/markview.lua"]
  MV --> AC["autocmds.lua"]
  AC --> PA["parser.lua"]
  PA --> RE["renderer.lua"]
  RE --> HL["highlights.lua"]
  MV --> SP["spec.lua"]
```

## Essayer
```vim
:TSInstall markdown markdown_inline html latex typst yaml
```
Puis, dans `init.lua` : `vim.pack.add({ "https://github.com/OXY2DEV/markview.nvim" })`.

## Coût et pièges
Neovim 0.10.3 minimum, parseurs tree-sitter, police Unicode. Ne pas charger en différé. Quelques bogues d'affichage connus.

## Ce que ce n'est pas
Pas un export ni un rendu fidèle de LaTeX : syntaxe de base approchée en Unicode. Inutile hors de Neovim.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À essayer si tu travailles dans Neovim sur des notes avec formules ; sinon ton éditeur prévisualise déjà le Markdown.

