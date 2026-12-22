---
schema: 1
depot: V13Axel/neotest-pest
source_readme_sha: d95c379a00dd6961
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

# V13Axel/neotest-pest

> **Adaptateur Neotest** pour lancer les tests PHP Pest depuis Neovim.

## Le problème
Neotest ne sait pas découvrir ni lire les tests Pest sans adaptateur.

## Ce que ça fait vraiment
Gère Pest 2 à 4, jeux de données, blocs `describe()`, exécution parallèle.
Détecte Laravel Sail et lit les résultats JUnit.

## Comment c'est branché
```mermaid
flowchart TD
  I["init.lua"] --> C["config.lua"]
  I --> U["utils.lua"]
  S["scripts/test"] --> D["discover_positions_spec.lua"]
  D --> I
  I --> P["tests/Pest.php"]
```

## Essayer
```lua
require('neotest').run.run()
require('neotest').run.run(vim.fn.expand('%'))
```

## Coût et pièges
Neovim, Neotest et PHP avec Pest ; avec Sail, le chemin des résultats doit être visible de l'éditeur.

## Ce que ce n'est pas
Pas un lanceur de tests autonome ni compatible avec d'autres éditeurs.

## Alternatives
- olimorris/neotest-phpunit : adaptateur PHPUnit dont ce projet dérive.

## Pour toi
À ignorer : outillage PHP, sauf si tu maintiens un projet Laravel sous Neovim.

