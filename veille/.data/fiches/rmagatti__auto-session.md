---
schema: 1
depot: rmagatti/auto-session
source_readme_sha: ed62fe62379db020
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

# rmagatti/auto-session

> **Plugin** Neovim qui sauvegarde et restaure automatiquement les sessions par dossier.

## Le problème
Fermer Neovim fait perdre fichiers ouverts et disposition des fenêtres.

## Ce que ça fait vraiment
Sauvegarde à la sortie et restaure au démarrage la session du dossier courant, éventuellement par branche git. Filtre les dossiers, offre un sélecteur (Telescope, Snacks, Fzf-Lua) et des hooks.

## Comment c'est branché
```mermaid
flowchart TD
  A["autocmds.lua"] --> I["init.lua"]
  C["config.lua"] --> I
  I --> L["lib.lua"]
  G["git.lua"] --> L
  I --> P["pickers/init.lua"]
  P --> T["telescope.lua"]
```

## Essayer
Aucune commande shell documentée ; déclarer `rmagatti/auto-session` dans Lazy.nvim puis, dans Neovim :
```bash
:AutoSession save
:AutoSession search
```

## Coût et pièges
Gratuit. Une erreur de configuration peut faire échouer la restauration et désactive alors la sauvegarde.

## Ce que ce n'est pas
Ni un gestionnaire de projets ni un multiplexeur. Ne restaure rien si Neovim est lancé avec un fichier en argument, par défaut.

## Alternatives
non documenté

## Pour toi
À surveiller si tu codes sous Neovim : petit confort utile pour jongler entre dépôts et branches.

