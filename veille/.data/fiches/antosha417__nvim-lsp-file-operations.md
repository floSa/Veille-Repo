---
schema: 1
depot: antosha417/nvim-lsp-file-operations
source_readme_sha: 5b4d7bf6f6d61de6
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

# antosha417/nvim-lsp-file-operations

> **Plugin Neovim** qui prévient les serveurs LSP des créations, renommages et suppressions de fichiers.

## Le problème
Renommer un fichier dans l'explorateur de Neovim laisse les imports pointer vers l'ancien nom. Il faut les corriger à la main.

## Ce que ça fait vraiment
Il écoute les événements de neo-tree, nvim-tree ou triptych et envoie les requêtes `workspace.fileOperations` aux serveurs LSP. La commande `:LFO` et une API Lua permettent de déclencher les mêmes opérations.

## Comment c'est branché
```mermaid
flowchart TD
  cmd["plugin/lsp-file-operations.lua"] --> init["init.lua"]
  init --> conf["config.lua"]
  init --> util["util.lua"]
  init --> log["log.lua"]
  test["scripts/test-all.sh"] --> spec["spec/"]
  spec --> init
```

## Essayer
```bash
# commande tapée dans Neovim
:LFO rename <PATH/TO/NEW_FILE>
```

## Coût et pièges
L'ordre de chargement compte : l'explorateur doit être chargé avant ce plugin. Certains serveurs attendent aussi les capacités client étendues.

## Ce que ce n'est pas
Ce n'est pas un explorateur de fichiers, et l'effet dépend de ce que chaque serveur LSP sait faire.

## Alternatives
Crysthamus/nvim-file-operations : projet crédité comme base d'une partie de l'implémentation.

## Pour toi
À ignorer sauf si tu codes du Python dans Neovim, où il évite de casser des imports au renommage.

