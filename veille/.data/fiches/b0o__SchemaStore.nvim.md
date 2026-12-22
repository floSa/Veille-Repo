---
schema: 1
depot: b0o/SchemaStore.nvim
source_readme_sha: 6542955df7873c40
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

# b0o/SchemaStore.nvim

> Plugin Neovim qui fournit le catalogue SchemaStore aux serveurs JSON et YAML.

## Le problème
Sans schéma, l'éditeur ne valide ni ne complète les fichiers de configuration.

## Ce que ça fait vraiment
Il expose le catalogue à `jsonls` et `yamlls`. On peut sélectionner, ignorer, remplacer ou ajouter des schémas, y compris des fichiers locaux. Le catalogue est généré par un script.

## Comment c'est branché
```mermaid
flowchart TD
  GEN["generate.lua"] --> CAT["catalog.lua"]
  SG["scripts/generate"] --> GEN
  INIT["init.lua"] --> CAT
  TCAT["test/catalog.lua"] --> CAT
  TSS["test/schemastore.lua"] --> INIT
```

## Essayer
```lua
require('lspconfig').jsonls.setup {
  settings = { json = {
    schemas = require('schemastore').json.schemas(),
    validate = { enable = true },
  } },
}
```

## Coût et pièges
Gratuit, Apache-2.0. Pour yamlls, désactiver le schemaStore intégré. `select` et `ignore` s'excluent.

## Ce que ce n'est pas
Ce n'est pas un serveur de langage : jsonls ou yamlls doivent être installés à part.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À installer si tu édites des YAML de CI ou de déploiement dans Neovim : la validation attrape les erreurs avant le pipeline.

