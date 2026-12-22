---
schema: 1
depot: rebelot/kanagawa.nvim
source_readme_sha: 33562b00db10c756
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# rebelot/kanagawa.nvim

> **Thème de couleurs Neovim** inspiré de la vague de Kanagawa, en trois variantes.

## Le problème
Les thèmes par défaut colorent mal les groupes TreeSitter et les greffons populaires, ce qui fatigue sur de longues sessions.

## Ce que ça fait vraiment
Propose les variantes `wave`, `dragon` et `lotus`, avec prise en charge de TreeSitter et de nombreux greffons. Compile en bytecode Lua en option. Les couleurs de palette et de thème sont surchargeables. Exporte aussi la palette vers des terminaux et éditeurs, avec un contraste de 4,5:1.

## Comment c'est branché
```mermaid
flowchart TD
  CV["colors/kanagawa.vim"] --> IN["lua/kanagawa/init.lua"]
  IN --> TH["themes.lua"]
  CO["colors.lua"] --> TH
  LIB["lib/color.lua"] --> TH
  TH --> HI["highlights/init.lua"]
  HI --> PL["highlights/plugins.lua"]
```

## Essayer
```lua
use "rebelot/kanagawa.nvim"
```
```vim
colorscheme kanagawa
```

## Coût et pièges
Gratuit. Demande un Neovim récent et un terminal truecolor. Avec la compilation activée, relancer `:KanagawaCompile` après chaque changement de configuration.

## Ce que ce n'est pas
Ce n'est pas un greffon fonctionnel, seulement de l'apparence. `laststatus` et `cmdheight` doivent être réglés avant `setup`.

## Alternatives
Aucune nommée comme alternative ; tokyonight.nvim est seulement cité pour un style de diagnostics.

## Pour toi
Pur confort visuel pour utilisateur de Neovim : aucun enjeu technique pour un travail data ou IA.

