---
schema: 1
depot: stevearc/oil.nvim
source_readme_sha: fe4e334759560c20
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# stevearc/oil.nvim

> **Un explorateur de fichiers Neovim** qu'on modifie comme un tampon de texte.

## Le problème
Renommer, déplacer ou supprimer plusieurs fichiers dans un explorateur classique est laborieux.

## Ce que ça fait vraiment
Affiche un répertoire comme un tampon ; les modifications sont appliquées à l'enregistrement (`:w`).
Opère entre répertoires et entre adaptateurs : local, SSH, S3.
Aperçu, corbeille, opérations LSP ; support Git expérimental.

## Comment c'est branché
```mermaid
flowchart TD
  setup["init.lua"] --> view["view.lua"]
  view --> mut["mutator/init.lua"]
  mut --> conf["confirmation.lua"]
  mut --> files["adapters/files.lua"]
  mut --> ssh["adapters/ssh.lua"]
  mut --> s3["adapters/s3.lua"]
```

## Essayer
Ajouter `require("oil").setup()` dans `init.lua`, puis :
```bash
nvim .
nvim oil-s3://[bucket]/[path]
```

## Coût et pièges
Neovim 0.10 ou plus. La corbeille est désactivée par défaut : une suppression enregistrée est définitive. S3 demande `aws` configuré.

## Ce que ce n'est pas
Ce n'est pas une vue en arbre.
L'adaptateur SSH ne prend pas en charge les serveurs Windows.

## Alternatives
- mini.files : même principe avec une vue en colonnes.
- vim-vinegar : l'ancêtre, plus simple.
- neo-tree : si tu veux un arbre.

## Pour toi
À surveiller : pratique pour manipuler fichiers distants et S3 si tu travailles dans Neovim.

