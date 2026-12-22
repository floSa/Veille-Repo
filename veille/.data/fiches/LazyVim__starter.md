---
schema: 1
depot: LazyVim/starter
source_readme_sha: 9969960a98455417
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [matière insuffisante, dernier commit ancien]
verdict: ignorer
---

# LazyVim/starter

> **Modèle** de configuration pour démarrer avec la distribution LazyVim de Neovim.

## Le problème
Partir d'une configuration Neovim vide demande beaucoup de réglages.

## Ce que ça fait vraiment
Fournit un squelette : `init.lua` charge le gestionnaire qui installe LazyVim.
Des fichiers séparés accueillent options, raccourcis, autocommandes et extensions personnelles.

## Comment c'est branché
```mermaid
flowchart TD
  A["init.lua"] --> D["lua/config/lazy.lua"]
  D --> E["options.lua"]
  D --> F["keymaps.lua"]
  D --> G["autocmds.lua"]
  D --> H["lua/plugins/example.lua"]
```

## Essayer
Aucune commande documentée. Le README renvoie à la documentation de LazyVim.

## Coût et pièges
Gratuit. Neovim est nécessaire.
Peu de mouvement depuis décembre 2024, ce qui est courant pour un modèle.

## Ce que ce n'est pas
Pas la distribution elle-même, seulement son point de départ.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu passes à Neovim : ce n'est qu'un squelette de configuration d'éditeur.

