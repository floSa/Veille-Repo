---
schema: 1
depot: justinmk/guh.nvim
source_readme_sha: 0287905e1da79b25
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [compte à créer]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: []
verdict: surveiller
---

# justinmk/guh.nvim

> **Plugin Neovim pour consulter PR, issues et logs CI GitHub sans quitter l'éditeur.**

## Le problème
Relire une PR ou chercher un log CI oblige à passer au navigateur.
Les plugins existants sont plus lourds à configurer.

## Ce que ça fait vraiment
Une commande, `:Guh`, ouvre tout objet GitHub, y compris les notifications et les logs CI.
Les commentaires de diff apparaissent en split synchronisé, en diagnostics et dans la quickfix.
Tout passe par le CLI `gh` ; aucune configuration.

## Comment c'est branché
```mermaid
flowchart TD
  CMD["plugin/guh.lua"] --> GH["lua/guh/gh.lua"]
  GH --> ST["lua/guh/state.lua"]
  ST --> PR["lua/guh/pr.lua"]
  PR --> COM["lua/guh/comments.lua"]
  HL["lua/guh/health.lua"] --> GH
  T["test/gh_spec.lua"] --> GH
```

## Essayer
```bash
nvim
# dans nvim : :lua vim.pack.add{ 'https://github.com/justinmk/guh.nvim' }
# puis : :Guh neovim/neovim#35951
```

## Coût et pièges
Gratuit. Il faut Neovim 0.13 ou plus récent, `gh` et un compte GitHub.

## Ce que ce n'est pas
Ce n'est pas un client Git : vim-fugitive est suggéré pour ça.
L'auteur le présente comme en cours de développement et en bêta.

## Alternatives
pwntester/octo.nvim : à préférer pour un client GitHub plus complet, environ dix fois plus gros selon l'auteur.

## Pour toi
À surveiller si tu codes dans Neovim, pour la revue de PR et les logs CI ; sinon sans objet.

