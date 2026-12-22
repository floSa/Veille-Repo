---
schema: 1
depot: gh0stzk/dotfiles
source_readme_sha: 49981c4dda38c9f3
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

# gh0stzk/dotfiles

> **Environnement bspwm préconfiguré** avec dix-huit thèmes, pour utilisateurs d'Arch Linux.

## Le problème
Configurer de zéro un gestionnaire de fenêtres cohérent demande beaucoup de temps.

## Ce que ça fait vraiment
Installe bspwm avec thèmes à palettes manuelles propagées aux terminaux, rofi, barres et neovim, un éditeur de thèmes, des fonds animés et une configuration zsh.

## Comment c'est branché
```mermaid
flowchart TD
  I["RiceInstaller"] --> RC["bspwmrc"]
  K["sxhkdrc"] --> BIN["config/bspwm/bin"]
  BIN --> R["rices theme-config.bash"]
  R --> M["config/modules"]
  M --> RF["rofi-themes"]
  M --> B["bars"]
  M --> E["eww"]
```

## Essayer
```bash
curl -LO http://gh0stzk.github.io/dotfiles/RiceInstaller
chmod +x RiceInstaller
./RiceInstaller
```

## Coût et pièges
Arch ou dérivés avec systemd. Conçu pour 1600x900 à 96 DPI. Le script est téléchargé en HTTP : le lire avant exécution.

## Ce que ce n'est pas
Pas un environnement de bureau complet ni une configuration portable hors Arch.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : personnalisation de bureau, et inutilisable sous WSL ou Ubuntu en l'état.

