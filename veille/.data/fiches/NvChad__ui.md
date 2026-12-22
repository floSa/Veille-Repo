---
schema: 1
depot: NvChad/ui
source_readme_sha: 4168a178218882d6
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# NvChad/ui

> **Plugin Neovim** qui ajoute barre d'état, onglets, tableau de bord et thèmes à sa configuration.

## Le problème
Assembler soi-même statusline, tabline, tableau de bord et thèmes dans Neovim demande plusieurs plugins à accorder.

## Ce que ça fait vraiment
Fournit statusline (quatre styles), tabufline avec buffers par onglet, terminaux, aide-mémoire des raccourcis, nvdash, renommage et signature LSP, coloration des codes couleur.
Base46 applique les thèmes à ces modules ; `MasonInstallAll` installe les outils Mason déclarés.

## Comment c'est branché
```mermaid
flowchart TD
  NI["lua/nvchad/init.lua"] --> NC["lua/nvconfig.lua"]
  NI --> B46["lua/nvchad/base46/init.lua"]
  NI --> STL["stl statusline"]
  NI --> TAB["tabufline"]
  NI --> DSH["nvdash"]
  B46 --> CMP["cmp et blink"]
```

## Essayer
Aucune commande shell documentée : on déclare `nvchad/ui`, `nvchad/base46` et `plenary.nvim` dans son fichier de plugins et on crée `lua/chadrc.lua`.

## Coût et pièges
Gratuit. Il faut Neovim, un `chadrc.lua` de même structure que `nvconfig.lua` et le cache base46 chargé dans `init.lua`.

## Ce que ce n'est pas
Pas une distribution complète à lui seul ni un gestionnaire de plugins.
Licence GPL-3.0 à considérer si on redistribue le code.

## Alternatives
- Telescope : le README le propose pour choisir un thème à la place de volt.

## Pour toi
Ignorer : c'est du confort d'éditeur, sans apport pour un travail data ou MLOps, sauf si tu vis déjà dans Neovim.

