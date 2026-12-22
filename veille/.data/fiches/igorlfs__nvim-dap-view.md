---
schema: 1
depot: igorlfs/nvim-dap-view
source_readme_sha: 2fdbefe76d03417d
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# igorlfs/nvim-dap-view

> Interface de débogage pour Neovim, branchée sur nvim-dap.

## Le problème
`nvim-dap` pilote le débogueur mais laisse l'affichage des variables, de la pile et des points d'arrêt à construire.

## Ce que ça fait vraiment
Elle offre expressions surveillées, pile d'appels, points d'arrêt, inspection et modification des variables, REPL, valeurs en texte virtuel et survol. Les sections se changent depuis la winbar.

## Comment c'est branché
```mermaid
flowchart TD
  PLUG["plugin/dap-view.lua"] --> API["lua/dap-view.lua"]
  API --> ACT["actions.lua"]
  API --> AUTO["autocmds.lua"]
  COMP["complete.lua"] --> ACT
  ACT --> VIEWS["sections et vues"]
  AUTO --> VIEWS
```

## Essayer
```lua
vim.pack.add({
 { src = "https://github.com/igorlfs/nvim-dap-view", version = vim.version.range("1.*") },
})
```
Puis `:DapViewOpen` pendant une session de débogage.

## Coût et pièges
Gratuit, GPL-3.0. Neovim 0.11 minimum et `nvim-dap` configuré avec un adaptateur.

## Ce que ce n'est pas
Ce n'est pas un débogueur : sans `nvim-dap` et adaptateur, elle ne fait rien.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À essayer si tu débogues du Python dans Neovim ; dans un autre éditeur, sans objet.

