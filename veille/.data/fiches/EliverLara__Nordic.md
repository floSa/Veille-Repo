---
schema: 1
depot: EliverLara/Nordic
source_readme_sha: a6d9cbac754a071a
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, matière insuffisante]
verdict: ignorer
---

# EliverLara/Nordic

> **Thème GTK** aux couleurs de la palette Nord, pour les bureaux Linux.

## Le problème
Les thèmes par défaut ne proposent pas une apparence sombre cohérente en palette Nord.

## Ce que ça fait vraiment
Thème GTK 3.20 et plus, écrit en SCSS et compilé avec Gulp.
Couvre aussi GTK 4, GNOME Shell, Cinnamon, KDE et Xfce d'après le code.

## Comment c'est branché
```mermaid
flowchart TD
  G3["gtk-3.0 scss"] --> GU["Gulpfile.js"]
  G4["gtk-4.0 scss"] --> GU
  GS["gnome-shell.scss"] --> GU
  CIN["cinnamon.scss"] --> GU
  GU --> CSS["gtk.css"]
  CSS --> IDX["index.theme"]
  KDE["kde/"] --> IDX
```

## Essayer
```bash
gsettings set org.gnome.desktop.interface gtk-theme "Nordic"
gsettings set org.gnome.desktop.wm.preferences theme "Nordic"
```

## Coût et pièges
Gratuit. Extraire d'abord l'archive dans `~/.themes/` ou `/usr/share/themes/`.

## Ce que ce n'est pas
Ce n'est pas un outil logiciel, seulement de l'apparence. Licence GPL-3.0.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car c'est purement esthétique et sans effet sur ton travail.

