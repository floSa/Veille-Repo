---
schema: 1
depot: garymjr/nvim-snippets
source_readme_sha: 187bf9acb4e53dfd
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# garymjr/nvim-snippets

> **Plugin Neovim** utilisant des snippets au format VSCode avec `vim.snippet` natif.

## Le problème
Les collections de snippets VSCode ne sont pas lisibles directement par le moteur natif de Neovim.

## Ce que ça fait vraiment
Charge des fichiers JSON de snippets et les fait développer par `vim.snippet`.
Prend en charge friendly-snippets et propose une source nvim-cmp.
Permet d'étendre ou d'ignorer des types de fichiers et de choisir les dossiers de recherche.

## Comment c'est branché
```mermaid
flowchart TD
  A["lua/snippets/config/init.lua"] --> B["lua/snippets/init.lua"]
  B --> C["utils/init.lua"]
  D["fichiers JSON"] --> C
  C --> E["utils/builtin.lua"]
  B --> F["utils/cmp.lua"]
  C --> G["vim.snippet"]
  F --> G
```

## Essayer
```bash
# configuration lazy.nvim, en Lua et non en shell
"garymjr/nvim-snippets"
```

## Coût et pièges
Gratuit. Neovim 0.10 ou plus récent requis.
Les raccourcis Tab et Shift-Tab sont à définir soi-même ; dernier push en 2024.

## Ce que ce n'est pas
Ce n'est pas un moteur de complétion : nvim-cmp est optionnel et séparé.
Les snippets eux-mêmes ne sont pas fournis sans friendly-snippets.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour la veille métier, car c'est un confort d'éditeur et le dépôt ne bouge plus depuis 2024.

