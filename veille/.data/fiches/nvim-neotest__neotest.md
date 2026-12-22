---
schema: 1
depot: nvim-neotest/neotest
source_readme_sha: d63683ef94a9c610
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# nvim-neotest/neotest

> Cadre pour lancer et suivre des tests dans Neovim, pour développeurs utilisant cet éditeur.

## Le problème
Lancer un test précis et lire son erreur oblige à quitter l'éditeur.

## Ce que ça fait vraiment
Il lance le test le plus proche, un fichier ou une suite, avec des adaptateurs par lanceur.
Il affiche résumé, sorties, diagnostics et statuts en marge.
Il surveille les fichiers et débogue via nvim-dap.
Un adaptateur Python existe.

## Comment c'est branché
```mermaid
flowchart TD
  pl["plugin/neotest.lua"] --> ini["neotest/init.lua"]
  ini --> mod["client et consommateurs"]
  mod --> asy["async.lua"]
  tst["tests/unit"] --> mod
  gen["scripts/gendocs.lua"] --> doc["doc/neotest.txt"]
```

## Essayer
```lua
require("neotest").run.run()
require("neotest").run.run(vim.fn.expand("%"))
```

## Coût et pièges
Gratuit ; nvim-nio, un adaptateur et souvent un analyseur treesitter sont requis.

## Ce que ce n'est pas
Pas un lanceur de tests en soi.
Le README le qualifie de logiciel à un stade précoce.

## Alternatives
Aucune nommée comme remplaçante dans le README.

## Pour toi
À ignorer sauf si tu codes dans Neovim : confort d'édition, sans effet sur tes pipelines.

