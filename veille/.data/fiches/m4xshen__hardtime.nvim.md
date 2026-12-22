---
schema: 1
depot: m4xshen/hardtime.nvim
source_readme_sha: f2a2ada5385bf2e2
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# m4xshen/hardtime.nvim

> Greffon Neovim qui freine les touches répétées pour apprendre des déplacements plus efficaces.

## Le problème
On s'habitue à marteler `hjkl`, les flèches et la souris. Ces réflexes ralentissent l'édition sans qu'on les remarque.

## Ce que ça fait vraiment
Il bloque, ou signale seulement, une touche répétée trop vite et propose le mouvement adapté. Il désactive par défaut la souris. La commande `:Hardtime report` liste les mauvaises habitudes les plus fréquentes, tirées d'un journal local. Seuils, touches et conseils se configurent.

## Comment c'est branché
```mermaid
flowchart TD
  I["init.lua"] --> C["config.lua"]
  I --> U["util.lua"]
  I --> CM["command.lua"]
  I --> L["log.lua"]
  CM --> R["report.lua"]
  R --> L
```

## Essayer
Pas de commande shell. Déclaration lazy.nvim du README :
```lua
{ "m4xshen/hardtime.nvim", lazy = false, dependencies = { "MunifTanjim/nui.nvim" }, opts = {} }
```

## Coût et pièges
Gratuit ; Neovim 0.10 minimum et nui.nvim. Le blocage gêne au début, le mode `hint` est plus doux.

## Ce que ce n'est pas
Ce n'est pas un tutoriel Vim complet. Sans Neovim, il est inutilisable.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : entraînement personnel à l'éditeur, sans effet sur vos modèles ni vos pipelines.

