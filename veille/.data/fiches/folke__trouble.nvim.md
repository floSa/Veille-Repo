---
schema: 1
depot: folke/trouble.nvim
source_readme_sha: a2da02b85364f335
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: surveiller
---

# folke/trouble.nvim

> **Extension Neovim** qui regroupe diagnostics, références et listes quickfix dans une fenêtre.

## Le problème
Les erreurs et références LSP sont dispersées entre listes natives peu lisibles.

## Ce que ça fait vraiment
Affiche diagnostics, définitions, références, symboles et appels entrants ou sortants.
Reçoit aussi les résultats de Telescope et de fzf-lua.
Vues en arbre avec filtres, tris et formats configurables, plusieurs fenêtres à la fois.
Composant de barre d'état.

## Comment c'est branché
```mermaid
flowchart TD
  CMD["command.lua"] --> API["api.lua"]
  API --> SRC["sources/lsp.lua"]
  SRC --> ITEM["item.lua"]
  ITEM --> FILT["filter.lua"]
  FILT --> TREE["tree.lua"]
  TREE --> VIEW["view/init.lua"]
  VIEW --> REN["view/render.lua"]
```

## Essayer
```bash
Trouble diagnostics toggle
Trouble symbols toggle pinned=true win.relative=win win.position=right
```
Commandes Neovim ; installation avec un gestionnaire comme lazy.nvim.

## Coût et pièges
Gratuit (Apache-2.0). Neovim 0.9.2 minimum, client LSP configuré, police avec icônes recommandée.

## Ce que ce n'est pas
Ce n'est pas un serveur LSP ni un linter : il affiche ce qu'ils produisent.
La version actuelle est une réécriture ; les anciennes configurations sont à revoir.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller si tu codes dans Neovim, car il rend les diagnostics Python lisibles ; sinon sans objet.

