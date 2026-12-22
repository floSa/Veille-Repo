---
schema: 1
depot: b0o/incline.nvim
source_readme_sha: 659f1f40ad412661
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

# b0o/incline.nvim

> Plugin Neovim de petites barres d'état flottantes, une par fenêtre.

## Le problème
Avec une barre d'état globale, on ne sait plus quel fichier est dans quelle fenêtre, et la winbar native prend une ligne.

## Ce que ça fait vraiment
Une fonction Lua de rendu décrit le contenu de chaque barre : nom, icône, diagnostics, différences Git. On règle position, marges et conditions de masquage selon curseur, focus ou type de tampon.

## Comment c'est branché
```mermaid
flowchart TD
  INIT["init.lua"] --> CFG["config/init.lua"]
  CFG --> VAL["validate.lua"]
  INIT --> MAN["manager.lua"]
  MAN --> WL["winline.lua"]
  MAN --> DEB["debounce.lua"]
  WL --> HL["highlight.lua"]
```

## Essayer
```lua
require('incline').setup()
```

## Coût et pièges
Gratuit, MIT. Neovim requis ; les exemples avancés demandent nvim-web-devicons, nvim-navic ou gitsigns.

## Ce que ce n'est pas
Ce n'est pas une barre d'état globale prête à l'emploi : le style se code soi-même.

## Alternatives
Aucune nommée dans le README ; la winbar intégrée de Neovim est la solution native.

## Pour toi
À ignorer sauf si tu codes dans Neovim avec plusieurs fenêtres : confort visuel seulement.

