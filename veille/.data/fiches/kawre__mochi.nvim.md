---
schema: 1
depot: kawre/mochi.nvim
source_readme_sha: 200e2e565eccbe69
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# kawre/mochi.nvim

> Bibliothèque Neovim pour construire des interfaces réactives décrites comme du HTML/CSS, avec moteur de layout en Rust.

## Le problème
Construire une interface dans Neovim oblige à redessiner les buffers à la main et à gérer les fenêtres soi-même.

## Ce que ça fait vraiment
On décrit des éléments (blocs, flex, grid) avec des propriétés proches du CSS. Un moteur Rust calcule la mise en page, peint et ne renvoie à Neovim que les différences. Signaux, memos et effets mettent à jour les parties touchées. Un skill pour agents de code et un `llms.txt` sont fournis.

## Comment c'est branché
```mermaid
flowchart LR
  A[API Lua] --> B[Signaux et effets]
  B --> C[Moteur Rust]
  C --> D[layout]
  D --> E[paint]
  E --> F[diff]
  F --> G[patches du buffer]
```

## Essayer
```bash
npx skills add kawre/mochi.nvim
npx skills add kawre/mochi.nvim --skill mochi -g -a claude-code -y
make test
make bench
```
Dans Neovim : `:Mochi playground`, `:Mochi inspect`, `:checkhealth mochi`.

## Coût et pièges
Gratuit. Il faut Neovim 0.10+ et `curl` pour télécharger le moteur, ou Rust 1.85+ pour le compiler (Rust n'est pas dans la liste des prérequis). API susceptible de changer avant la 1.0.

## Ce que ce n'est pas
Ce n'est pas un plugin prêt à l'emploi : c'est une base pour écrire ses propres interfaces. Ce n'est pas stable avant la 1.0, et il n'a aucun rapport avec le web réel malgré le vocabulaire CSS.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : intéressant si tu bricoles ton éditeur et pilotes Neovim avec des agents, mais sans lien direct avec la data ou le MLOps, et l'API reste instable.

