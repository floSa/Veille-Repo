---
schema: 1
depot: hedyhli/outline.nvim
source_readme_sha: 2b4b9d3b804ee0df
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

# hedyhli/outline.nvim

> Barre latérale Neovim qui affiche l'arbre des symboles du code.

## Le problème
Dans un long fichier, on perd la structure et on cherche les fonctions à la main.

## Ce que ça fait vraiment
Elle tire les symboles du LSP, de CoC, du Markdown, de Norg ou des pages man, suit le curseur, replie l'arbre, prévisualise et permet renommer ou lancer des actions de code. C'est une reprise corrigée de symbols-outline.nvim.

## Comment c'est branché
```mermaid
flowchart TD
  INIT["init.lua"] --> SIDE["sidebar.lua"]
  SIDE --> PROV["providers/init.lua"]
  PROV --> LSP["nvim-lsp.lua"]
  PROV --> MD["markdown.lua"]
  SIDE --> PARSE["parser.lua"]
  PARSE --> VIEW["view.lua"]
```

## Essayer
```lua
require("outline").setup({})
```

## Coût et pièges
Gratuit, MIT. Neovim 0.7 minimum (0.8 conseillé) et un client LSP configuré. L'appel à `setup()` est obligatoire.

## Ce que ce n'est pas
Ce n'est pas un serveur de langage ni un explorateur de fichiers.

## Alternatives
Le README renvoie à une liste d'alternatives sans les nommer dans l'extrait lu.

## Pour toi
À ignorer hors Neovim ; dans Neovim, utile pour parcourir un gros module Python.

