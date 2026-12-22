---
schema: 1
depot: stevearc/quicker.nvim
source_readme_sha: 6ca9eb11c7982ee2
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# stevearc/quicker.nvim

> **Extension** Neovim qui rend la fenêtre quickfix lisible et modifiable, pour développeurs.

## Le problème
La fenêtre quickfix native est austère et ne permet pas de corriger sur place des résultats répartis dans plusieurs fichiers.

## Ce que ça fait vraiment
Coloration syntaxique des résultats et affichage de lignes de contexte autour de chacun.
Le tampon est éditable : `:w` reporte les changements dans les fichiers concernés.
Une API permet d'ouvrir, fermer, basculer, déplier et replier la liste.

## Comment c'est branché
```mermaid
flowchart TD
  I["lua/quicker/init.lua"] --> CF["lua/quicker/config.lua"]
  I --> D["display.lua"]
  D --> CT["context.lua"]
  D --> H["highlight.lua"]
  I --> E["editor.lua"]
  E --> FC["filecache.lua"]
  FC --> FS["fs.lua"]
```

## Essayer
```sh
git clone --depth=1 https://github.com/stevearc/quicker.nvim.git \
  "${XDG_DATA_HOME:-$HOME/.local/share}"/nvim/site/pack/quicker/start/quicker.nvim
```
Puis `require("quicker").setup()` dans la configuration.

## Coût et pièges
Gratuit, Neovim 0.10 ou plus. Il s'approprie `quickfixtextfunc` : d'autres extensions de quickfix entrent en conflit.

## Ce que ce n'est pas
Pas un moteur de recherche : il affiche et édite des résultats produits ailleurs.
Sans Neovim, il n'a aucune utilité.

## Alternatives
- nvim-bqf : ajoute un aperçu flottant et fzf, compatible.
- trouble.nvim : interface distincte pour les mêmes listes.
- replacer.nvim : autre quickfix éditable, incompatible avec celui-ci.

## Pour toi
À surveiller si tu codes dans Neovim, car l'édition multi-fichiers depuis la quickfix fait gagner du temps sur les renommages ; sinon sans objet.

