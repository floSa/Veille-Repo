---
schema: 1
depot: MagicDuck/grug-far.nvim
source_readme_sha: 3931462030512866
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# MagicDuck/grug-far.nvim

> **Extension Neovim** de recherche et remplacement sur tout un projet, pour développeurs.

## Le problème
Les remplacements multi-fichiers en ligne de commande sont aveugles : on découvre les erreurs après coup, et les options de `rg` s'oublient.

## Ce que ça fait vraiment
Ouvre un buffer avec des champs qui pilotent `ripgrep` ou `ast-grep`, affiche les résultats avec un diff, puis remplace ou resynchronise les lignes éditées à la main. Gère l'historique, la liste quickfix, l'aperçu et un remplacement calculé par script Lua ou Vimscript.

## Comment c'est branché
```mermaid
flowchart TD
  A["plugin/grug-far.lua"] --> B["lua/grug-far.lua"]
  B --> C["farBuffer.lua"]
  C --> D["inputs.lua"]
  D --> E["actions/search.lua"]
  E --> F["engine/ripgrep.lua"]
  E --> G["engine/astgrep.lua"]
  C --> H["render.lua"]
```

## Essayer
Aucune commande shell. Installation avec lazy.nvim par la déclaration `'MagicDuck/grug-far.nvim'` suivie de `require('grug-far').setup({})`, puis `:GrugFar` dans Neovim et `:checkhealth grug-far` en cas de souci.

## Coût et pièges
Neovim 0.11 ou plus et `ripgrep` 14 ou plus. `ast-grep` et une police Nerd Font sont facultatifs. La synchronisation est désactivée en multiligne et réservée à `ripgrep`.

## Ce que ce n'est pas
Pas un moteur de recherche : il habille `rg` et `ast-grep`. Pas un outil de refactorisation sémantique, et inutile hors de Neovim.

## Alternatives
nvim-spectre : le plugin d'origine du genre, cité comme inspiration.

## Pour toi
À surveiller : utile si tu codes dans Neovim, sinon sans objet puisque l'outil n'existe pas hors de cet éditeur.

