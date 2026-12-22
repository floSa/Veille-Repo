---
schema: 1
depot: suketa/nvim-dap-ruby
source_readme_sha: 1fd7fccd04db6543
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# suketa/nvim-dap-ruby

> **Extension de nvim-dap** qui configure le débogage Ruby avec debug.rb dans Neovim.

## Le problème
Brancher debug.rb à nvim-dap demande d'écrire soi-même adaptateur et configurations.

## Ce que ça fait vraiment
Un seul fichier Lua déclare les configurations de lancement et d'attachement.
Débogue le fichier courant, un fichier ou toute la suite RSpec.
S'intègre à Rails, y compris en lançant le serveur depuis Neovim.

## Comment c'est branché
```mermaid
flowchart TD
A1["lua/dap-ruby.lua"] --> B1["nvim-dap"]
B1 --> B2["debug.rb rdbg"]
A1 --> B3["RSpec"]
B2 --> C1["fichier courant"]
B2 --> C2["bin/rails server"]
```

## Essayer
```bash
bundle add debug
RUBY_DEBUG_OPEN=true RUBY_DEBUG_HOST=127.0.0.1 RUBY_DEBUG_PORT=38698 bin/rails server
```

## Coût et pièges
Ruby, Neovim et nvim-dap requis.
En cas de `ECONNREFUSED`, ajouter `require "debug/open_nonstop"` dans l'environnement de développement.

## Ce que ce n'est pas
Pas un débogueur en soi : il configure debug.rb.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer sauf si tu codes en Ruby sous Neovim, ce qui sort d'un profil Python et MLOps.

