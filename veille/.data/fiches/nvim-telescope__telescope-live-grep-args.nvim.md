---
schema: 1
depot: nvim-telescope/telescope-live-grep-args.nvim
source_readme_sha: 5150562c55935b2e
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: surveiller
---

# nvim-telescope/telescope-live-grep-args.nvim

> **Extension Telescope** pour passer des arguments ripgrep pendant une recherche dans Neovim.

## Le problème
La recherche en direct de Telescope ne permet pas d'ajouter des filtres ripgrep à la volée.

## Ce que ça fait vraiment
La saisie accepte des arguments comme `--no-ignore`, `-t` ou `--iglob` et un dossier cible. Des actions citent la requête, et des raccourcis cherchent le mot sous le curseur ou la sélection.

## Comment c'est branché
```mermaid
flowchart TD
  EX["live_grep_args.lua"] --> PP["prompt_parser.lua"]
  EX --> HE["helpers.lua"]
  EX --> AI["actions/init.lua"]
  AI --> QP["quote_prompt.lua"]
  SH["shortcuts.lua"] --> EX
```

## Essayer
```bash
:lua require("telescope").extensions.live_grep_args.live_grep_args()
make test
```

## Coût et pièges
Demande Neovim, telescope.nvim et un outil de recherche comme ripgrep. Des en-têtes du README mentionnent CC0, mais aucune licence n'est reconnue au catalogue.

## Ce que ce n'est pas
Pas un moteur de recherche propre : il transmet les arguments à la commande sous-jacente.

## Alternatives
Aucune citée ; le `live_grep` intégré suffit si les filtres sont inutiles.

## Pour toi
À surveiller pour les utilisateurs de Neovim, car il facilite la recherche dans de grands dépôts.

