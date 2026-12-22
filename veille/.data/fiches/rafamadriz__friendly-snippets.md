---
schema: 1
depot: rafamadriz/friendly-snippets
source_readme_sha: 4b8c7012f07660f5
ecrite_le: 2026-12-22
nature: dataset
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# rafamadriz/friendly-snippets

> **Collection de snippets** au format VS Code, pour utilisateurs de Neovim et Vim.

## Le problème
Un moteur de snippets arrive vide : il faut écrire soi-même les gabarits de chaque langage.

## Ce que ça fait vraiment
Fournit des fichiers JSON de snippets par langage, maintenus par la communauté.
Des extensions par framework (Rails, Django, Vue) sont présentes mais désactivées par défaut.
Fonctionne avec tout moteur lisant les snippets VS Code : LuaSnip, vim-vsnip, coc-snippets.

## Comment c'est branché
```mermaid
flowchart TD
  PKG["package.json"] --> PY["snippets/python/python.json"]
  PKG --> JS["snippets/javascript"]
  PKG --> GL["snippets/global.json"]
  PKG --> FW["snippets/frameworks"]
  VAL["debug/validate-snippets.js"] --> PY
```

## Essayer
Avec lazy.nvim, ligne à placer dans la configuration :
```lua
{ "rafamadriz/friendly-snippets" }
```

## Coût et pièges
Gratuit. Avec LuaSnip, ajouter `lazy_load()` et déclarer la dépendance, sinon les snippets peuvent ne pas être détectés.

## Ce que ce n'est pas
Ce n'est pas un moteur de snippets : il en faut un à côté.
L'exclusion et l'extension par type de fichier relèvent du moteur.

## Alternatives
Aucune nommée dans le README comme remplacement.

## Pour toi
À surveiller seulement si tu codes sous Neovim, où il évite d'écrire les gabarits Python à la main.

