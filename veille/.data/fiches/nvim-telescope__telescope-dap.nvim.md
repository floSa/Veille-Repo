---
schema: 1
depot: nvim-telescope/telescope-dap.nvim
source_readme_sha: 2719e42d718d122d
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [dernier commit ancien]
verdict: surveiller
---

# nvim-telescope/telescope-dap.nvim

> **Extension Telescope** affichant les données du débogueur nvim-dap, pour les utilisateurs de Neovim.

## Le problème
L'interface interne de nvim-dap est rudimentaire pour parcourir points d'arrêt, variables et piles d'appels.

## Ce que ça fait vraiment
Propose des sélecteurs Telescope pour commandes, configurations, points d'arrêt, variables et frames.
Remplace l'interface interne de `dap` : toute commande qui l'utilise ouvre un prompt Telescope.
Les frames de code externe sont surlignées avec `NvimDapSubtleFrame`.
Tout le code tient dans `dap.lua`.

## Comment c'est branché
```mermaid
flowchart TD
  TL["telescope.nvim"] --> DAP["_extensions/dap.lua"]
  ND["nvim-dap"] --> DAP
  TS["nvim-treesitter (optionnel)"] --> DAP
  DAP --> CM["commands et configurations"]
  DAP --> BP["list_breakpoints"]
  DAP --> VF["variables et frames"]
```

## Essayer
```bash
# dans la configuration Neovim (Lua), après telescope.setup()
# require('telescope').load_extension('dap')
# puis, dans Neovim : :Telescope dap commands
```

## Coût et pièges
Gratuit. Exige nvim-dap et telescope.nvim.
Le dernier push date de 2024 ; la surcharge de l'interface de dap est automatique une fois l'extension chargée.

## Ce que ce n'est pas
Pas un débogueur : les adaptateurs restent à configurer dans nvim-dap.
Pas d'interface de débogage complète avec panneaux.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller : pertinent seulement si tu débogues du Python dans Neovim ; sinon il ne touche pas ton flux de travail.

