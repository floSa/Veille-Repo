---
schema: 1
depot: elifouts/Dotfiles
source_readme_sha: 3c8a23a3b2ce74f1
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# elifouts/Dotfiles

> Configuration personnelle Arch Linux et Hyprland avec barre et panneaux Quickshell.

## Le problème
Monter un bureau Hyprland cohérent demande d'assembler barre, lanceur, verrouillage et thème pièce par pièce.

## Ce que ça fait vraiment
Il fournit des styles, des variantes bureau ou portable et des profils : lanceur, écran d'accueil, panneau de réglages, lecteur, fonds d'écran dont les couleurs sont propagées par Pywal. Des configurations Neovim, Starship et Firefox complètent. Un script installe tout ou une barre seule.

## Comment c'est branché
```mermaid
flowchart TD
  INST["install.sh"] --> HL["hyprland.lua"]
  HL --> ST["Modern/base/style.lua"]
  HL --> SES["session.sh"]
  SES --> QS["quickshell/shell.qml"]
  QS --> SH["Modern/Shell.qml"]
  COL["color-apply.sh"] --> WAL[".config/wal/templates"]
```

## Essayer
```bash
cd && git clone --depth 1 https://github.com/elifouts/Dotfiles.git
cd ~/Dotfiles/InstallScripts
chmod +x install.sh
./install.sh
```

## Coût et pièges
Gratuit, GPL-3.0. Arch Linux et Hyprland requis. Le script propose de sauvegarder `~/.config` avant de remplacer ; lire le script avant de le lancer.

## Ce que ce n'est pas
Ce n'est pas une distribution portable : c'est la configuration de l'auteur, conçue pour Pywal.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer hors ricing Hyprland : aucun apport pour le travail data.

