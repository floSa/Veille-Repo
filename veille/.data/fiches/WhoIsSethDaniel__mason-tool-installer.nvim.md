---
schema: 1
depot: WhoIsSethDaniel/mason-tool-installer.nvim
source_readme_sha: 0b60834426a822ff
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: surveiller
---

# WhoIsSethDaniel/mason-tool-installer.nvim

> **Installation automatique** des serveurs de langage et linters Neovim déclarés en liste.

## Le problème
Mason installe les outils à la main, un par un. Reproduire le même environnement sur une autre machine est fastidieux.

## Ce que ça fait vraiment
La liste `ensure_installed` est comparée aux paquets présents, puis Mason installe ou met à jour. Versions épinglables, conditions, délai au démarrage, anti-rebond en heures, commandes de nettoyage et événements utilisateur.

## Comment c'est branché
```mermaid
flowchart TD
  PL["plugin/mason-tool-installer.lua"] --> INIT["lua/mason-tool-installer/init.lua"]
  CFG["ensure_installed"] --> INIT
  INIT --> MASON["Mason"]
  SE["selene.toml"] --> INIT
  NV["neovim.yml"] --> SE
```

## Essayer
```bash
cd <plugin dir>
git clone https://github.com/WhoIsSethDaniel/mason-tool-installer.nvim
```

## Coût et pièges
Gratuit, exige Mason. Les noms lspconfig, null-ls ou nvim-dap demandent les passerelles correspondantes.

## Ce que ce n'est pas
Ce n'est pas un gestionnaire de paquets : tout le travail est fait par Mason. `:MasonToolsClean` supprime ce qui n'est pas dans la liste.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller si vous versionnez une configuration Neovim partagée entre machines ; sinon Mason seul suffit.

