---
schema: 1
depot: nanozuki/tabby.nvim
source_readme_sha: 58fd0fb7259dff06
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: surveiller
---

# nanozuki/tabby.nvim

> **Ligne d'onglets** configurable en Lua pour Neovim, destinée à ceux qui travaillent par onglets.

## Le problème
La ligne d'onglets native est pauvre, et les « bufferlines » listent des fichiers ouverts plutôt que les onglets. Organiser plusieurs espaces de fenêtres devient pénible.

## Ce que ça fait vraiment
Une fonction Lua de rendu reçoit un objet `line` (onglets, fenêtres, tampons) et retourne des nœuds colorés. Le plugin ajoute le renommage d'onglets, un sélecteur de fenêtre et un mode saut à une touche. Cinq presets évitent d'écrire la fonction soi-même.

## Comment c'est branché
```mermaid
flowchart TD
  PL["plugin/tabby.vim"] --> IN["lua/tabby/init.lua"]
  IN --> TL["lua/tabby/tabline.lua"]
  PRE["presets.lua"] --> TL
  TL --> TB["feature/tabs.lua"]
  TL --> WN["feature/wins.lua"]
  TL --> BL["module/builder.lua"]
  BL --> RN["module/render.lua"]
  RN --> HL["module/highlight.lua"]
```

## Essayer
```bash
make play
make clear-play
```
Depuis le dépôt cloné, avec la configuration placée dans `playground/config.lua`.

## Coût et pièges
Gratuit. Les icônes de fichiers demandent nvim-web-devicons ou mini.icons, et les presets une police Nerd Font.

## Ce que ce n'est pas
Ce n'est pas une bufferline : il affiche des onglets contenant des fenêtres. La version majeure suivante (v3) doit retirer les API dépréciées et le vimscript.

## Alternatives
Aucune comparée dans le README.

## Pour toi
À surveiller si vous codez sous Neovim avec plusieurs onglets ; sans rapport avec le travail data ou MLOps, c'est un confort d'éditeur.

