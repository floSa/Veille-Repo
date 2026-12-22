---
schema: 1
depot: aznhe21/actions-preview.nvim
source_readme_sha: 972e694f1c5b23e4
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# aznhe21/actions-preview.nvim

> **Greffon Neovim qui prévisualise le diff des actions de code LSP.**

## Le problème
Appliquer une action de code à l'aveugle oblige à annuler si le résultat déçoit.

## Ce que ça fait vraiment
Calcule le diff de chaque action et l'affiche dans Telescope, mini.pick, snacks ou nui.
La coloration peut passer par delta, diff-so-fancy ou une commande au choix.

## Comment c'est branché
```mermaid
flowchart TD
  INIT["init.lua"] --> CFG["config.lua"]
  INIT --> ACT["action.lua"]
  INIT --> BI["backend/init.lua"]
  ACT --> HL["highlight.lua"]
  BI --> TE["telescope.lua"]
  BI --> SN["snacks.lua"]
```

## Essayer
Avec packer.nvim :
```lua
use { "aznhe21/actions-preview.nvim" }
```

## Coût et pièges
Gratuit ; Neovim 0.10 minimum et un des sélecteurs pris en charge.
Certains serveurs de langage ne permettent aucun aperçu.

## Ce que ce n'est pas
Pas un serveur de langage : il n'ajoute aucune action.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu codes dans Neovim, auquel cas c'est un confort sans enjeu data.

