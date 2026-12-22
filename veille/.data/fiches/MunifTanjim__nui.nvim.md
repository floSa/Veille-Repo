---
schema: 1
depot: MunifTanjim/nui.nvim
source_readme_sha: 1553090aeae136c2
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# MunifTanjim/nui.nvim

> **Bibliothèque** Lua de composants d'interface, pour les auteurs de greffons Neovim.

## Le problème
Créer des fenêtres flottantes, menus ou saisies avec l'API brute de Neovim est verbeux.
Chaque greffon réécrit la même plomberie.

## Ce que ça fait vraiment
Offre des blocs de contenu (texte, ligne, table, arbre) et des composants (popup, input, menu, split, layout).
Les composants s'étendent par héritage grâce à une petite bibliothèque d'objets incluse.
Des tests accompagnent chaque module.

## Comment c'est branché
```mermaid
flowchart TD
  OB["nui/object"] --> PP["nui/popup"]
  OB --> TX["nui/text"]
  TX --> LN["nui/line"]
  PP --> IP["nui/input"]
  PP --> MN["nui/menu"]
  PP --> LY["nui/layout"]
  SP["nui/split"] --> LY
```

## Essayer
Aucune commande shell. Le README donne la ligne pour `vim-plug` :
```bash
Plug 'MunifTanjim/nui.nvim'
```

## Coût et pièges
Gratuit. Demande Neovim 0.5.0 au minimum.
La ligne ci-dessus se place dans la configuration de Neovim, pas dans un terminal.

## Ce que ce n'est pas
Pas un greffon utilisable tel quel : elle sert à en construire.
Aucune fonction visible sans code Lua.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu écris un greffon Neovim : c'est une brique de développement d'interface, pas un outil data.

