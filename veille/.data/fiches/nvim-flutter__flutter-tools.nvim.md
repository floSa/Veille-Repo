---
schema: 1
depot: nvim-flutter/flutter-tools.nvim
source_readme_sha: 02ab9baadc8ed0fe
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# nvim-flutter/flutter-tools.nvim

> **Greffon Neovim** pour lancer, déboguer et recharger à chaud des applications Flutter et Dart.

## Le problème
Développer en Flutter dans Neovim demande de piloter à la main le processus, les appareils et le serveur d'analyse.

## Ce que ça fait vraiment
Il configure `dartls`, lance l'application avec rechargement à chaud et choisit appareils et émulateurs.
Il ajoute un arbre des widgets, des guides, les logs, DevTools et le débogage via nvim-dap.
Des configurations par projet (flavor, cible, variables) se déclarent dans `.nvim.lua`.

## Comment c'est branché
```mermaid
flowchart TD
  ft["flutter-tools.lua"] --> cmd["commands.lua"]
  ft --> lsp["lsp/init.lua"]
  cmd --> job["runners/job_runner.lua"]
  cmd --> dev["devices.lua"]
  job --> dap["dap.lua"]
  job --> vm["vm_service.lua"]
  lsp --> out["outline.lua"]
```

## Essayer
Aucune commande shell : ajouter `nvim-flutter/flutter-tools.nvim` avec `plenary.nvim` via lazy.nvim ou `vim.pack`, puis `:FlutterRun`.

## Coût et pièges
Gratuit ; Neovim 0.11 minimum et le SDK Flutter installé.
Ne pas configurer `dartls` avec lspconfig en plus, et le canal `master` de Flutter peut poser problème.

## Ce que ce n'est pas
Il ne fournit ni l'autocomplétion ni les actions de code : cela reste la configuration LSP de Neovim.

## Alternatives
- emacs-lsp/lsp-dart : la même chose pour Emacs.
- coc-flutter : si tu utilises déjà coc.

## Pour toi
À ignorer : il ne sert qu'à du développement mobile Flutter, hors périmètre data et IA.

