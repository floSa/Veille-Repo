---
schema: 1
depot: pmizio/typescript-tools.nvim
source_readme_sha: e50401b8e244a98b
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [Node]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# pmizio/typescript-tools.nvim

> **Plugin Neovim TypeScript** qui parle directement à tsserver, pour les gros projets.

## Le problème
`typescript-language-server` peut être très lent ou planter sur de grands projets.

## Ce que ça fait vraiment
Lance tsserver avec sa propre boucle d'entrées-sorties, sans proxy.
Traduit entre LSP et le protocole tsserver.
Commandes pour organiser les imports, corriger et renommer des fichiers.

## Comment c'est branché
```mermaid
flowchart TD
  A["init.lua"] --> E["request_router.lua"]
  A --> B["config.lua"]
  E --> F["request_queue.lua"]
  E --> H["protocol/text_document/"]
  F --> J["rpc.lua"]
  J --> K["process.lua"]
  K --> L["tsserver.lua"]
```

## Essayer
Installation via lazy.nvim, puis :
```lua
require("typescript-tools").setup {}
```

## Coût et pièges
Neovim 0.11, plenary, TypeScript 4.0 et Node requis. Retirer la configuration de l'ancien serveur.

## Ce que ce n'est pas
Se déclare en bêta précoce.
Pas un formateur ni un linter.

## Alternatives
typescript-language-server : serveur LSP classique que ce plugin remplace.

## Pour toi
À ignorer : utile seulement à qui code du TypeScript dans Neovim.

