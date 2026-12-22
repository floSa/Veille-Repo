---
schema: 1
depot: ej-shafran/compile-mode.nvim
source_readme_sha: 90b8ba9fc6a8b103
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

# ej-shafran/compile-mode.nvim

> **Plugin Neovim** reproduisant le mode compilation d'Emacs, pour relancer des commandes.

## Le problème
Relancer une commande et sauter aux erreurs depuis le terminal interrompt l'édition.

## Ce que ça fait vraiment
Exécute une commande dans un tampon dédié et la relance à volonté.
Analyse les erreurs avec des expressions régulières et permet d'y sauter.
Suit les changements de dossier, filtre ou rend les séquences ANSI, avec extensions Telescope et Lualine.

## Comment c'est branché
```mermaid
flowchart TD
  PC["plugin/command.lua"] --> IN["compile-mode/init.lua"]
  IN --> CI["config/internal.lua"]
  IN --> ER["errors/init.lua"]
  IN --> DR["dir.lua"]
  IN --> AN["ansi.lua"]
  IN --> TE["extensions/telescope.lua"]
  SP["spec/"] --> IN
```

## Essayer
```bash
# configuration Lazy (Lua) :
# { "ej-shafran/compile-mode.nvim", version = "^5.0.0",
#   dependencies = { "nvim-lua/plenary.nvim" } }
# puis, dans Neovim : :Compile
```

## Coût et pièges
Neovim 0.10 minimum et plenary.nvim. Commande par défaut `make -k`, à adapter par type de fichier.

## Ce que ce n'est pas
Pas un système de build ni un linter.
La couleur ANSI avancée demande baleia.nvim.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller : utile si tu lances tests et scripts Python depuis Neovim, sinon sans objet.

