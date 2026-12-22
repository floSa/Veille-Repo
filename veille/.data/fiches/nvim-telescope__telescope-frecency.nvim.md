---
schema: 1
depot: nvim-telescope/telescope-frecency.nvim
source_readme_sha: c0c63ca3bdf5a360
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# nvim-telescope/telescope-frecency.nvim

> **Extension Telescope** qui classe les fichiers par fréquence et récence d'ouverture.

## Le problème
Une recherche de fichiers classique ne remonte pas en tête ceux que l'on ouvre tout le temps.

## Ce que ça fait vraiment
Tient une base de scores des fichiers édités et trie le sélecteur en conséquence. Des étiquettes `:workspace_tag:` limitent les résultats à un dossier, y compris `CWD` et `LSP`. La version 2 utilise une décroissance exponentielle.

## Comment c'est branché
```mermaid
flowchart TD
  EXT["_extensions/frecency.lua"] --> INIT["frecency/init.lua"]
  INIT --> PICK["picker.lua"]
  PICK --> FIND["finder.lua"]
  FIND --> DB["database.lua"]
  DB --> V2["v2/database.lua"]
  PICK --> SORT["sorter/default.lua"]
```

## Essayer
```bash
:Telescope frecency
:Telescope frecency workspace=CWD
bin/run-tests
```

## Coût et pièges
Neovim 0.11.7 et telescope.nvim requis. La 2.0.0 migre la base et modifie le classement ; l'ancien fichier est conservé.

## Ce que ce n'est pas
Pas une recherche dans le contenu des fichiers. Les fichiers jamais ouverts ne sont bien classés qu'avec un espace de travail.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller si votre éditeur est Neovim : utile dans les gros dépôts, sans rapport avec la data.

