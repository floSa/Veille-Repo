---
schema: 1
depot: folke/lazydev.nvim
source_readme_sha: 178593216eca8210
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

# folke/lazydev.nvim

> **Plugin Neovim** configurant LuaLS à la demande pour éditer sa configuration en Lua.

## Le problème
Charger toutes les bibliothèques des plugins dans LuaLS ralentit la complétion.

## Ce que ça fait vraiment
Il n'ajoute à l'espace de travail que les modules appelés par `require` ou annotés dans les fichiers ouverts.
Il charge aussi des extensions de LLS-Addons.
Il fournit des sources de complétion pour nvim-cmp, blink.cmp et coq_nvim.

## Comment c'est branché
```mermaid
flowchart TD
  CF["config.lua"] --> I["init.lua"]
  I --> B["buf.lua"]
  B --> W["workspace.lua"]
  P["pkg.lua"] --> W
  W --> L["lspconfig.lua"]
  W --> C["cmp.lua"]
```

## Essayer
Installation en Lua avec lazy.nvim, sans commande shell :
```bash
# { "folke/lazydev.nvim", ft = "lua", opts = {} }
```

## Coût et pièges
Gratuit ; Neovim 0.10 minimum. Désactiver neodev.nvim.

## Ce que ce n'est pas
Pas un serveur de langage. Les types d'un plugin non appelé par `require` manquent sauf préchargement.

## Alternatives
- folke/neodev.nvim : prédécesseur, à désinstaller.

## Pour toi
Utile uniquement si tu configures Neovim en Lua ; sans rapport avec la data.

