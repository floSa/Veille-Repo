---
schema: 1
depot: folke/lazy.nvim
source_readme_sha: 3c7e08215fde2ffd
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

# folke/lazy.nvim

> **Gestionnaire de plugins Neovim** avec chargement différé, pour ceux qui configurent leur éditeur.

## Le problème
Beaucoup de plugins ralentissent le démarrage et leurs versions dérivent d'une machine à l'autre.

## Ce que ça fait vraiment
Installe et met à jour les plugins, charge sur événement, commande, type de fichier ou raccourci.
Un fichier `lazy-lock.json` fige les versions ; interface et profilage intégrés.
Clones partiels et compilation en cache des modules Lua.

## Comment c'est branché
```mermaid
flowchart TD
  C["config.lua"] --> S["plugin.lua"]
  S --> L["loader.lua"]
  S --> M["manage/init.lua"]
  M --> G["git.lua"]
  M --> K["lock.lua"]
  L --> H["handler/init.lua"]
  M --> V["view/init.lua"]
```

## Essayer
Aucune commande documentée dans le README : voir le site de documentation.

## Coût et pièges
Gratuit. Neovim 0.8 avec LuaJIT, Git 2.19 ; luarocks pour les rockspecs, police Nerd optionnelle.

## Ce que ce n'est pas
Pas une distribution Neovim préconfigurée.
Inutile hors de Neovim.

## Alternatives
non documenté

## Pour toi
À surveiller : adopte-le si tu édites sous Neovim, pour des environnements reproductibles ; sinon sans objet.

