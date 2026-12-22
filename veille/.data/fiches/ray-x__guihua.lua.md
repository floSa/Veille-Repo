---
schema: 1
depot: ray-x/guihua.lua
source_readme_sha: 6185170f363b11cd
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# ray-x/guihua.lua

> **Bibliothèque Lua de fenêtres flottantes et de listes pour les auteurs de plugins Neovim.**

## Le problème
Chaque plugin Neovim doit sinon recoder listes, aperçus et recherche floue.
Les `vim.ui.select` et `vim.ui.input` par défaut restent sommaires.

## Ce que ça fait vraiment
Fournit fenêtres flottantes, vues liste et texte, aperçus et vue de diff.
Remplace `vim.ui.input` et `vim.ui.select`.
Trie en recherche floue avec fzy, en Lua pur ou via FFI après compilation.
Propose un catalogue à onglets.

## Comment c'est branché
```mermaid
flowchart TD
  A["init.lua"] --> B["gui.lua"]
  B --> D["listview.lua"]
  B --> E["textview.lua"]
  D --> F["view.lua"]
  F --> G["floating.lua"]
  D --> K["listviewctrl.lua"]
  K --> L["lua/fzy/init.lua"]
  L --> M["match.c"]
```

## Essayer
```bash
python3 scripts/git_commit_agent.py --dry-run
```
C'est un outil du dépôt lui-même. L'installation se fait via lazy.nvim ou Packer avec `build = 'cd lua/fzy && make'`.

## Coût et pièges
Gratuit (MIT). La version FFI demande `make` et un compilateur C.
La documentation d'usage se limite aux fichiers de test.

## Ce que ce n'est pas
Pas un plugin utile seul : c'est surtout une dépendance d'autres plugins (Navigator.lua est cité).
Ce n'est pas un moteur de recherche de fichiers complet.

## Alternatives
- Aucune alternative nommée dans le README.

## Pour toi
Ignorer : utile seulement si tu écris un plugin Neovim ou utilises un plugin qui en dépend.

