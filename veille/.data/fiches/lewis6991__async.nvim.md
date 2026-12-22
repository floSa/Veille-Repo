---
schema: 1
depot: lewis6991/async.nvim
source_readme_sha: e5d8d591f616b55e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# lewis6991/async.nvim

> **Concurrence structurée** en Lua 5.1 sur coroutines, pour auteurs de plugins Neovim.

## Le problème
Les callbacks imbriqués rendent l'ordre, les erreurs et l'annulation difficiles à suivre.
Les tâches d'arrière-plan n'ont pas de propriétaire clair.

## Ce que ça fait vraiment
`run` crée des tâches ; les parents attendent leurs enfants, les erreurs remontent, l'annulation descend.
`wrap` transforme une fonction à callback en fonction asynchrone.
`iter`, `timeout` et `semaphore` coordonnent les tâches.
Hors Neovim, on fournit les liaisons de boucle d'événements.

## Comment c'est branché
```mermaid
flowchart TD
AS["lua/async.lua"] --> CO["_core.lua"]
CO --> FU["_future.lua"]
CO --> RU["_runtime.lua"]
CO --> ER["_errors.lua"]
AS --> SE["_semaphore.lua"]
TS["test/async_spec.lua"] --> AS
```

## Essayer
Aucune commande shell ; dans Neovim :
```bash
# lua : vim.pack.add({ 'https://github.com/lewis6991/async.nvim' })
# lua : local async = require('async')
```

## Coût et pièges
Gratuit, sans service.
`detach()` sort une tâche de la portée parente : à réserver au travail de fond.

## Ce que ce n'est pas
Pas un ordonnanceur à threads : tout passe par la boucle d'événements.
Pas un plugin utilisateur.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer sauf si tu écris des plugins Neovim, sinon le modèle de concurrence n'est qu'une lecture intéressante.

