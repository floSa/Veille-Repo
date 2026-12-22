---
schema: 1
depot: folke/neoconf.nvim
source_readme_sha: 09e97154bc009111
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# folke/neoconf.nvim

> **Extension** Neovim gérant les réglages globaux et par projet en JSON, pour développeurs.

## Le problème
Régler les serveurs de langage par projet oblige à modifier sa configuration Lua globale.

## Ce que ça fait vraiment
Fusionne réglages globaux et `.neoconf.json` local, avec rechargement à chaud des serveurs LSP.
Importe les réglages de VS Code, coc.nvim et nlsp-settings.
Autocomplétion des réglages par schémas.

## Comment c'est branché
```mermaid
flowchart TD
  IN["init.lua"] --> WS["workspace.lua"]
  WS --> SE["settings.lua"]
  SE --> IM["import.lua"]
  SE --> JS["jsonc.lua"]
  IN --> PL["plugins/lspconfig.lua"]
  SC["schema.lua"] --> SJ["schemas/"]
```

## Essayer
```lua
{ "folke/neoconf.nvim" }
require("neoconf").setup({})
```

## Coût et pièges
Gratuit, Neovim 0.7.2 minimum. `setup` doit précéder `nvim-lspconfig`.

## Ce que ce n'est pas
Pas un gestionnaire de serveurs de langage ni une configuration Neovim complète.
La section API mélange les noms Neodev et Neoconf.

## Alternatives
- nlsp-settings.nvim : source de réglages que neoconf sait importer.

## Pour toi
À surveiller si tu travailles sous Neovim sur plusieurs projets Python : les réglages LSP par dépôt évitent de bricoler ta configuration.

