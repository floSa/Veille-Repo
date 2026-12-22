---
schema: 1
depot: nvim-lualine/lualine.nvim
source_readme_sha: 8d24072158cc8c9a
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# nvim-lualine/lualine.nvim

> **Barre de statut configurable pour Neovim, écrite en Lua.**

## Le problème
La barre de statut par défaut est pauvre, et les alternatives anciennes ralentissent le démarrage.

## Ce que ça fait vraiment
Affiche des sections composées de modules (mode, branche git, diagnostics, fichier, LSP), avec thèmes et extensions. Elle ne charge que les composants demandés et accepte des fonctions Lua comme composants.

## Comment c'est branché
```mermaid
flowchart TD
  main["lualine.lua"] --> conf["config.lua"]
  main --> comp["component.lua"]
  comp --> comps["components/"]
  main --> hl["highlight.lua"]
  hl --> themes["themes/"]
  main --> ext["extensions/"]
```

## Essayer
```lua
require('lualine').setup()
```

## Coût et pièges
Neovim 0.7 au minimum. Police corrigée nécessaire pour les icônes.

## Ce que ce n'est pas
Pas un thème de couleurs ni une distribution Neovim. La mesure de performance du README date de 2022.

## Alternatives
- lightline : comparé dans le README, temps de démarrage proche.
- airline : comparé, démarrage nettement plus lent.

## Pour toi
À ignorer en veille : greffon d'éditeur connu, à installer seulement si tu travailles dans Neovim.

