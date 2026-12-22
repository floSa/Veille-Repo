---
schema: 1
depot: yioneko/nvim-vtsls
source_readme_sha: 51d9ba5a2b0cb9aa
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# yioneko/nvim-vtsls

> **Plugin Neovim** ajoutant des commandes au serveur de langage TypeScript vtsls.

## Le problème
Les fonctions propres à vtsls (renommage de fichier, aller à la source) ne sont pas exposées par défaut dans Neovim.

## Ce que ça fait vraiment
Ajoute `:VtsExec` et `:VtsRename`, avec mise à jour des chemins d'import.
Propose tri et nettoyage des imports, correction globale et choix de la version TypeScript.
Fournit une configuration serveur par défaut pour nvim-lspconfig.

## Comment c'est branché
```mermaid
flowchart TD
  A["plugin/init.lua"] --> B["lua/vtsls/init.lua"]
  B --> C["config.lua"]
  B --> D["commands.lua"]
  B --> E["lspconfig.lua"]
  B --> F["rename.lua"]
  D --> G["async.lua"]
  D --> H["move_to_file.lua"]
```

## Essayer
```bash
# dans Neovim, pas dans un shell
:VtsExec organize_imports
:VtsRename ancien.ts nouveau.ts
```

## Coût et pièges
Gratuit. Il suppose vtsls et nvim-lspconfig déjà en place.
Aucune licence déclarée, et plus d'un an sans push.

## Ce que ce n'est pas
Ce n'est pas requis pour utiliser vtsls : le README le précise.
Les bugs du serveur sont à remonter en amont.

## Alternatives
- typescript-tools.nvim : cité parmi les inspirations.
- typescript.nvim : autre inspiration citée.

## Pour toi
À ignorer sauf si tu écris du TypeScript sous Neovim, car le bénéfice est nul hors de ce cas.

