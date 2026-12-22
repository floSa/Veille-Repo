---
schema: 1
depot: barrettruth/diffs.nvim
source_readme_sha: 42584801c0480685
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: surveiller
---

# barrettruth/diffs.nvim

> **Coloration syntaxique Treesitter des diffs dans Neovim, pour qui relit du code.**

## Le problème
Les diffs de Neovim perdent la coloration du langage.
La relecture devient plus lente.

## Ce que ça fait vraiment
Colore les diffs dans fugitive, Neogit et le type `diff`, jusqu'au mot ou au caractère.
La commande `:Diff` compare à toute révision et propose une revue du dépôt.
Détecte et résout les conflits de fusion.

## Comment c'est branché
```mermaid
flowchart TD
  PL["plugin/diffs.lua"] --> INIT["init.lua"]
  INIT --> CMD["commands.lua"]
  CMD --> PAR["parser.lua"]
  PAR --> HL["highlight.lua"]
  HL --> REN["render.lua"]
  INIT --> ATT["runtime/attach.lua"]
  ATT --> HL
```

## Essayer
```bash
nvim
# :lua vim.pack.add({ 'https://github.com/barrettruth/diffs.nvim' })
# :Diff review
```

## Coût et pièges
Gratuit, Neovim 0.9 au moins (`vim.pack` demande 0.12). Peut entrer en conflit avec diffview.nvim, mini.diff ou git-conflict.nvim.

## Ce que ce n'est pas
Ce n'est pas un client Git.
Chaque bloc est analysé isolément, la coloration peut être imparfaite.

## Alternatives
Aucune présentée comme alternative dans le README.

## Pour toi
À surveiller si Neovim est ton éditeur, pour la relecture de code ; sinon sans objet.

