---
schema: 1
depot: L3MON4D3/LuaSnip
source_readme_sha: 1fd6208ef06b9c50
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

# L3MON4D3/LuaSnip

> **Moteur de snippets pour Neovim**, écrit en Lua, pour développeurs qui veulent des gabarits dynamiques.

## Le problème
Les snippets statiques ne gèrent ni choix, ni transformations, ni contenu calculé.

## Ce que ça fait vraiment
Gère tabstops, choix, snippets imbriqués, dynamiques et à déclencheur par expression régulière.
Charge des collections au format VSCode, SnipMate ou Lua.
Déduit le type de fichier au curseur via Treesitter.
Fonctionne avec l'autocomplétion via `nvim-cmp` et `cmp_luasnip`.

## Comment c'est branché
```mermaid
flowchart TD
  PV["plugin/luasnip.lua"] --> CF["lua/luasnip/config.lua"]
  CF --> DC["default_config.lua"]
  CF --> TY["_types.lua"]
  EX["Examples/snippets.lua"] --> CF
  TM["tests/test_master.sh"] --> TI["tests/integration"]
```

## Essayer
```bash
make install_jsregexp
```
Installation par gestionnaire de plugins (lazy, Packer, vim-plug).

## Coût et pièges
Neovim 0.9 minimum. `jsregexp` demande `make` et un compilateur C, surtout sous Windows.

## Ce que ce n'est pas
Ne fournit pas les snippets eux-mêmes : il faut une collection comme friendly-snippets.
Les fonctions complètes exigent d'écrire en Lua.

## Alternatives
- vsnip.vim : projet qui a inspiré LuaSnip, cité dans le README.

## Pour toi
À surveiller : utile seulement si tu codes dans Neovim et répètes souvent des gabarits Python ou YAML.

