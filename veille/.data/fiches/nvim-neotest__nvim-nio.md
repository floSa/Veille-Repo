---
schema: 1
depot: nvim-neotest/nvim-nio
source_readme_sha: 8825be3104ad6b32
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# nvim-neotest/nvim-nio

> **Bibliothèque Lua** d'entrées-sorties asynchrones pour les auteurs de plugins Neovim.

## Le problème
Écrire des appels asynchrones dans Neovim avec des callbacks complique la logique et la gestion des erreurs.

## Ce que ça fait vraiment
Elle propose des tâches basées sur les coroutines, inspirées d'asyncio, avec événements, fichiers, processus, fonctions `vim.loop`, saisie utilisateur et client LSP typé. Le `pcall` standard de Lua fonctionne pour les erreurs.

## Comment c'est branché
```mermaid
flowchart TD
  init["init.lua"] --> tasks["tasks.lua"]
  init --> control["control.lua"]
  proc["process.lua"] --> uv["uv.lua"]
  file["file.lua"] --> uv
  gen["generate_lsp_types.lua"] --> types["lsp-types.lua"]
  init --> lsp["lsp.lua"]
```

## Essayer
```lua
{ "nvim-neotest/nvim-nio" }
```

## Coût et pièges
Gratuit, sous MIT, sans option de configuration. Les fonctions asynchrones doivent être appelées depuis une tâche.

## Ce que ce n'est pas
Ce n'est pas un plugin utilisable seul par un utilisateur : c'est une dépendance de développement de plugins.

## Alternatives
Aucune présentée comme alternative ; le README crédite plenary.nvim et async.nvim comme inspirations.

## Pour toi
À ignorer sauf si tu écris un plugin Neovim ; en Python, asyncio couvre déjà ce besoin.

