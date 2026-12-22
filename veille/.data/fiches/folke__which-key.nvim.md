---
schema: 1
depot: folke/which-key.nvim
source_readme_sha: 217d47a50e156e09
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: surveiller
---

# folke/which-key.nvim

> **Un plugin Neovim** qui affiche les raccourcis disponibles pendant la frappe, pour ses utilisateurs.

## Le problème
Une configuration Neovim accumule des dizaines de raccourcis qu'on oublie.
Retrouver le bon oblige à relire sa configuration.

## Ce que ça fait vraiment
Ouvre une fenêtre flottante listant les suites possibles après une touche, à partir des attributs `desc`.
Organise les mappings en arbre, avec groupes, icônes et trois mises en page (`classic`, `modern`, `helix`).
Des plugins intégrés montrent marques, registres et suggestions orthographiques.
Un mode « hydra » garde la fenêtre ouverte.

## Comment c'est branché
```mermaid
flowchart TD
  init["lua/which-key/init.lua"] --> map["mappings.lua"]
  map --> tree["tree.lua"]
  init --> trig["triggers.lua"]
  trig --> state["state.lua"]
  state --> layout["layout.lua"]
  layout --> view["view.lua"]
  view --> win["win.lua"]
```

## Essayer
Installation via lazy.nvim avec la spécification `"folke/which-key.nvim"` ; en cas de souci, `:checkhealth which-key`.
Aucune commande shell dans le README.

## Coût et pièges
Gratuit ; Neovim 0.9.4 ou plus. La syntaxe des mappings a changé en v3 : les anciennes configurations sont à migrer.

## Ce que ce n'est pas
Ce n'est pas un gestionnaire de raccourcis hors de Neovim.
Il ne crée pas les raccourcis natifs qu'il décrit.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : utile si tu codes dans Neovim, sinon sans objet pour ton travail data.

