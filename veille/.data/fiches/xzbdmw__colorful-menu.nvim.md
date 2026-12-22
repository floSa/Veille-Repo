---
schema: 1
depot: xzbdmw/colorful-menu.nvim
source_readme_sha: 507c33aae55b05f8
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

# xzbdmw/colorful-menu.nvim

> **Greffon Neovim qui colore les menus de complétion avec treesitter.**

## Le problème
Les entrées de complétion, d'une seule couleur, mêlent nom, type et import.

## Ce que ça fait vraiment
Recompose chaque entrée du serveur de langage et lui applique le surlignage treesitter.
Gère notamment Python, Rust, Go, TypeScript et Lua, avec repli par type d'élément.
Fonctionne avec nvim-cmp, blink.cmp et la complétion native.

## Comment c'est branché
```mermaid
flowchart TD
  RB["repro_blink.lua"] --> INIT["init.lua"]
  RC["repro_cmp.lua"] --> INIT
  RN["repro_native_completion.lua"] --> INIT
  INIT --> UTIL["utils.lua"]
```

## Essayer
Avec lazy.nvim :
```lua
return { "xzbdmw/colorful-menu.nvim" }
```

## Coût et pièges
Gratuit ; il faut les analyseurs treesitter des langages et un moteur de complétion.

## Ce que ce n'est pas
Pas un moteur de complétion : uniquement de l'affichage.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf usage quotidien de Neovim : amélioration purement visuelle.

