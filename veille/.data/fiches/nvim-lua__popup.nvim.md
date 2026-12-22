---
schema: 1
depot: nvim-lua/popup.nvim
source_readme_sha: 2781fe30d6e292ca
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [dernier commit ancien]
verdict: ignorer
---

# nvim-lua/popup.nvim

> **Implémentation de l'API popup de Vim pour les auteurs de plugins Neovim.**

## Le problème
Les plugins écrits pour l'API `popup_*` de Vim n'ont pas d'équivalent direct dans Neovim.

## Ce que ça fait vraiment
Traduit les options de `popup_create` en options de fenêtres flottantes Neovim. Gère bordures, position, titre, délai, padding et retour à la ligne. Plusieurs fonctions manquent : filtres, callbacks, souris, fenêtres cachées.

## Comment c'est branché
```mermaid
flowchart TD
  TS["lua/tests/basic_popup_spec.lua"] --> IN["lua/popup/init.lua"]
  RD["README.md"] --> IN
  IN --> UT["utils.lua"]
  IN --> CP["_compat.lua"]
  IN --> NV["Fenêtres flottantes Neovim"]
```

## Essayer
```bash
# dans la configuration Vim (vim-plug), pas dans un shell
Plug 'nvim-lua/plenary.nvim'
Plug 'nvim-lua/popup.nvim'
```

## Coût et pièges
Gratuit. Dépend de plenary.nvim. Le README le marque comme travail en cours.

## Ce que ce n'est pas
Ce n'est pas une API complète : `pos` est partiel et ne marche pas avec les bordures. Aucune activité depuis juin 2024.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer pour un nouveau développement : inachevé et inactif, utile seulement comme dépendance d'un plugin que tu utilises déjà.

