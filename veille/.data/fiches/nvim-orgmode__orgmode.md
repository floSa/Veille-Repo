---
schema: 1
depot: nvim-orgmode/orgmode
source_readme_sha: c28cf0bc1f4a72e2
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# nvim-orgmode/orgmode

> Réimplémentation en Lua du mode Org d'Emacs, pour les utilisateurs de Neovim.

## Le problème
Les habitués d'Org perdent agenda et capture en passant à Neovim. Des notes en texte brut seules ne planifient rien.

## Ce que ça fait vraiment
Il analyse les fichiers org avec treesitter et fournit agenda, recherche par tags, capture et archivage. Il gère le pointage du temps, les dates répétées et l'export via Emacs ou pandoc. Les notifications et le serveur LSP sont expérimentaux.

## Comment c'est branché
```mermaid
flowchart TD
  P["ftplugin/org.lua"] --> I["orgmode/init.lua"]
  I --> F["files/init.lua"]
  F --> FL["files/file.lua"]
  FL --> Q["queries/org"]
  I --> A["agenda/init.lua"]
  I --> C["capture/init.lua"]
```

## Essayer
Pas de commande shell. Configuration Lua du README :
```lua
vim.pack.add({ 'https://github.com/nvim-orgmode/orgmode' })
require('orgmode').setup({
  org_agenda_files = '~/orgfiles/**/*',
  org_default_notes_file = '~/orgfiles/refile.org',
})
```

## Coût et pièges
Gratuit, mais Neovim 0.12.0 minimum. Les raccourcis et la syntaxe Org demandent un apprentissage.

## Ce que ce n'est pas
Ce n'est pas la parité avec Emacs : les greffons Emacs Org ne seront pas intégrés. Sans Neovim, il ne sert à rien.

## Alternatives
- dhruvasagar/vim-dotoo : le greffon qui a inspiré l'auteur.

## Pour toi
À ignorer sauf si vous organisez déjà vos notes en Org sous Neovim : outil personnel, sans effet sur votre métier.

