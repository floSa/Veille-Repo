---
schema: 1
depot: nvim-treesitter/nvim-treesitter
source_readme_sha: 57cecd99930a9f85
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# nvim-treesitter/nvim-treesitter

> **Installe les analyseurs** tree-sitter dans Neovim et fournit les requêtes de coloration et pliage.

## Le problème
La coloration par expressions régulières reste approximative.
Installer les analyseurs à la main est fastidieux.

## Ce que ça fait vraiment
Installe, met à jour et supprime les parseurs ; fournit les requêtes de coloration, pliage, injections et indentation.
La coloration elle-même vient de Neovim.
Permet d'ajouter des parseurs personnalisés.

## Comment c'est branché
```mermaid
flowchart TD
  CMD["plugin/nvim-treesitter.lua"] --> CONF["config.lua"]
  CMD --> ASY["async.lua"]
  FT["plugin/filetypes.lua"] --> QUE["runtime/queries/"]
  CONF --> QUE
  TST["tests/"] --> QUE
```

## Essayer
```lua
require('nvim-treesitter').install { 'rust', 'javascript', 'zig' }
```

## Coût et pièges
Neovim 0.12.0 ou plus, `tar`, `curl`, `tree-sitter-cli` 0.26.1 et un compilateur C. Réécriture incompatible : l'ancienne configuration est à refaire.

## Ce que ce n'est pas
Pas compatible avec le chargement différé.
L'indentation reste expérimentale.

## Alternatives
La branche `master` du même dépôt : figée, pour Nvim 0.11.

## Pour toi
À surveiller : utile si Neovim est ton éditeur, sinon sans objet.

