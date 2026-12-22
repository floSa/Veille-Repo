---
schema: 1
depot: A7Lavinraj/fyler.nvim
source_readme_sha: ca300d7bbb12dbde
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

# A7Lavinraj/fyler.nvim

> **Gestionnaire de fichiers** Neovim en arbre, éditable comme un tampon, inspiré d'oil.nvim.

## Le problème
Renommer ou déplacer des fichiers depuis un explorateur classique impose des raccourcis dédiés. Les outils de type tampon perdent souvent la vue en arbre.

## Ce que ça fait vraiment
La commande `:Fyler` ouvre un finder qui affiche l'arbre du dossier ; les modifications du tampon sont appliquées au système de fichiers. Des extensions ajoutent l'état git, la surveillance des changements et la corbeille. Il s'ouvre aussi depuis Lua, avec dossier racine et type de fenêtre au choix.

## Comment c'est branché
```mermaid
flowchart TD
  PL["plugin/fyler.lua"] --> CM["lua/fyler/command.lua"]
  CM --> FI["finder.lua"]
  FI --> ST["state.lua"]
  FI --> UI["lib/ui.lua"]
  FI --> SF["schemes/file.lua"]
  SF --> FS["lib/fs.lua"]
  FI --> GI["extensions/git.lua"]
  FS --> TR["extensions/trash.lua"]
```

## Essayer
```bash
nvim -c "lua vim.pack.add({ 'https://github.com/FylerOrg/fyler.nvim' })"
```
Puis `:Fyler` dans l'éditeur ; le README documente la ligne `vim.pack.add` et la commande.

## Coût et pièges
Gratuit, exige Neovim 0.11 ou plus. Les modifications touchent réellement le disque : vérifier avant d'enregistrer.

## Ce que ce n'est pas
Ce n'est pas un explorateur autonome hors de Neovim. Le README ne documente ni les options de configuration détaillées ni les limites connues.

## Alternatives
- oil.nvim : le modèle d'origine, édition de dossier comme tampon.
- Neo-tree : arbre latéral classique.
- Mini.files : explorateur léger de la suite mini.

## Pour toi
À surveiller si Neovim est votre éditeur et qu'oil.nvim vous manque d'une vue en arbre ; aucun apport direct pour le ML.

