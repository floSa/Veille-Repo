---
schema: 1
depot: josean-dev/dev-environment-files
source_readme_sha: fa4181e73ff974fb
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée]
verdict: ignorer
---

# josean-dev/dev-environment-files

> Fichiers de configuration personnels shell, terminal et Neovim, à titre d'inspiration.

## Le problème
Monter un environnement de terminal confortable depuis zéro prend du temps.

## Ce que ça fait vraiment
Dossiers reliables au répertoire personnel par GNU stow : zsh, WezTerm, tmux, Neovim, gestionnaires de fenêtres et barres.
Neovim charge ses plugins depuis `init.lua` via lazy.nvim.
Le README pointe vers des vidéos et articles détaillés.

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md"] --> Z["zsh/.zshrc"]
  W["wezterm/.wezterm.lua"] --> Z
  T["tmux/.tmux.conf"] --> Z
  R --> I["nvim init.lua"]
  I --> L["lazy.lua"]
  L --> P["josean/plugins"]
  I --> C["josean/core"]
```

## Essayer
```bash
stow nvim
```
Après avoir cloné le dépôt dans le dossier personnel et installé GNU stow.

## Coût et pièges
Gratuit, surtout pensé pour macOS. Nerd Font, Ripgrep et Neovim 0.9 ou plus requis ; aucune licence déclarée.

## Ce que ce n'est pas
Pas une distribution prête à l'emploi : l'auteur déconseille de les appliquer à l'aveugle.
Pas maintenu comme un produit, d'anciennes configs seront supprimées.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : réglages personnels d'éditeur, à piocher à la rigueur, sans enjeu métier.

