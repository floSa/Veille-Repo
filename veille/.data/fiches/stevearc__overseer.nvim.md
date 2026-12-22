---
schema: 1
depot: stevearc/overseer.nvim
source_readme_sha: e08170b6bbb46919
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

# stevearc/overseer.nvim

> **Gestionnaire de tâches** et de travaux pour Neovim, pour développeurs.

## Le problème
Lancer compilations et tests depuis l'éditeur oblige à jongler entre terminaux et à relire les erreurs à la main.

## Ce que ça fait vraiment
Détecte les tâches de make, npm, cargo ou `.vscode/tasks.json`, les lance et les suit dans une liste. Renvoie les erreurs vers les diagnostics et la quickfix, relance à la sauvegarde et enchaîne des étapes. S'intègre à Neotest, DAP et lualine.

## Comment c'est branché
```mermaid
flowchart TD
  A["plugin/overseer.lua"] --> B["commands.lua"]
  B --> C["component.lua"]
  B --> D["action_util.lua"]
  E["lua/neotest"] --> C
  F["lua/lualine"] --> B
  G["lua/resession"] --> B
```

## Essayer
```bash
git clone --depth=1 https://github.com/stevearc/overseer.nvim.git ~/.vim/bundle/
```
Puis `require("overseer").setup()`, `:OverseerRun` et `:OverseerToggle`.

## Coût et pièges
Neovim 0.11 ou plus (branche `nvim-0.x` sinon). Certains lanceurs de tâches ne sont pas pris en charge et demandent une définition personnalisée.

## Ce que ce n'est pas
Pas un système d'intégration continue ni un orchestrateur de pipelines : il exécute des tâches locales depuis l'éditeur.

## Alternatives
vim-dispatch est cité comme référence pour le make asynchrone.

## Pour toi
À surveiller : pratique pour lancer scripts et tests si tu codes dans Neovim, inutile autrement.

