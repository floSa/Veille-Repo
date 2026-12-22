---
schema: 1
depot: mistricky/codesnap.nvim
source_readme_sha: cc5729e5693767ff
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# mistricky/codesnap.nvim

> **Plugin Neovim** qui transforme un extrait de code sélectionné en image soignée.

## Le problème
Partager du code en capture d'écran donne des images peu lisibles et demande un outil externe.

## Ce que ça fait vraiment
Génère une image de la sélection, copiée ou enregistrée en PNG, SVG ou HTML, avec surlignage, fil d'Ariane, numéros de ligne et filigrane. Un mode ASCII existe. Le générateur Rust est téléchargé précompilé.

## Comment c'est branché
```mermaid
flowchart TD
  PL["plugin/codesnap.lua"] --> IN["codesnap/init.lua"]
  IN --> CF["config.lua"]
  IN --> FE["fetch.lua"]
  FE --> SO["generator .so"]
  IN --> GL["generator/src/lib.rs"]
  GL --> SC["snapshot_config.rs"]
```

## Essayer
```bash
CodeSnap
CodeSnapSave /path/to/your/snapshot.png
CodeSnapASCII
```

## Coût et pièges
Neovim 0.9 ou plus. Au premier lancement, un binaire est téléchargé. Sous Wayland, le presse-papiers peut se vider sans `wl-clip-persist`.

## Ce que ce n'est pas
Pas un outil hors Neovim. La configuration de la v2 est incompatible avec celle de la v1.

## Alternatives
CodeSnap, la bibliothèque et sa ligne de commande, si vous n'êtes pas sous Neovim.

## Pour toi
À ignorer sauf si vous publiez souvent du code depuis Neovim : confort sans effet sur le travail de fond.

