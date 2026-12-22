---
schema: 1
depot: marilari88/neotest-vitest
source_readme_sha: 237c1b64f6cc422a
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# marilari88/neotest-vitest

> **Adaptateur Vitest pour Neotest, pour lancer des tests depuis Neovim.**

## Le problème
Neotest ne sait pas découvrir ni exécuter les tests Vitest sans adaptateur.

## Ce que ça fait vraiment
Découvre les fichiers de test et les exécute avec Vitest, y compris en mode surveillance.
Options `is_test_file` et `filter_dir` pour les gros dépôts.

## Comment c'est branché
```mermaid
flowchart TD
  A["neotest-vitest/init.lua"] --> B["util.lua"]
  A --> C["assertions/init.lua"]
  A --> S["spec/basic.test.ts"]
  B --> V["vitest.config.ts"]
  J["scripts/test"] --> H["init_spec.lua"]
  H --> A
```

## Essayer
Aucune commande shell documentée : installer via lazy.nvim ou Packer, puis `:TSInstall javascript` dans Neovim.

## Coût et pièges
Gratuit (MIT). Demande Neovim, Neotest, Treesitter et un projet Vitest.
`test.each` est mal pris en charge ; le mainteneur répond selon son temps.

## Ce que ce n'est pas
Pas un lanceur de tests autonome.
Rien pour pytest.

## Alternatives
- neotest-jest : l'adaptateur Jest, dont celui-ci s'inspire.

## Pour toi
Ignorer sauf si tu écris du JavaScript avec Vitest dans Neovim.

