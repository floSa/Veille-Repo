---
schema: 1
depot: khaneliman/dotfiles
source_readme_sha: 1a6754596add1c1e
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, archivé, dernier commit ancien]
verdict: ignorer
---

# khaneliman/dotfiles

> **Fichiers de configuration personnels pour Linux, macOS et Windows, figés et archivés.**

## Le problème
Reconfigurer plusieurs machines à la main prend du temps.
Ces fichiers répondent d'abord au besoin de leur auteur.

## Ce que ça fait vraiment
Configurations de Hyprland, AwesomeWM, Gnome, yabai et Komorebi sous `dots/`.
`install.sh` ou `install.bat` détectent le système et copient les configurations choisies.
Les données personnelles sont masquées ou chiffrées avec Git-Crypt.

## Comment c'est branché
```mermaid
flowchart TD
  SH["install.sh"] --> SHR["scripts/shared.sh"]
  BAT["install.bat"] --> OS["scripts/os"]
  SHR --> OS
  OS --> DE["scripts/desktop-environment"]
  DE --> LIN["dots/linux"]
  OS --> MAC["dots/macos"]
  OS --> WIN["dots/windows"]
```

## Essayer
```bash
git clone --recurse-submodules https://github.com/khaneliman/dotfiles.git ~/.config/.dotfiles
./install.sh
```

## Coût et pièges
Les scripts écrivent dans ta configuration : les lire et sauvegarder avant. Aucune licence déclarée.

## Ce que ce n'est pas
Ce n'est pas un outil réutilisable clé en main.
L'auteur a migré vers un dépôt Nix, KhaneliNix.

## Alternatives
KhaneliNix : la configuration Nix qui remplace ce dépôt.

## Pour toi
À ignorer : dépôt archivé, au mieux une source d'idées de configuration.

