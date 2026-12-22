---
schema: 1
depot: B00merang-Project/Windows-10-Dark
source_readme_sha: b4111e8e6d30d40b
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft, dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# B00merang-Project/Windows-10-Dark

> **Thème GTK** imitant le mode sombre de Windows 10 sur un bureau Linux.

## Le problème
Qui vient de Windows ne retrouve pas ses repères visuels sous Linux. Habiller chaque composant du bureau à la main est long.

## Ce que ça fait vraiment
`index.theme` déclare le thème, avec des styles pour GTK 2, 3 et 4, les shells GNOME et Cinnamon, et les cadres de fenêtres Metacity, Xfwm4 et Openbox.

## Comment c'est branché
```mermaid
flowchart TD
  idx["index.theme"] --> g3["gtk-3.0/gtk.css"]
  idx --> g4["gtk-4.0/gtk.css"]
  idx --> gnome["gnome-shell.css"]
  idx --> cin["cinnamon.css"]
  idx --> xfwm["xfwm4/themerc"]
```

## Essayer
Aucune commande : télécharger le `.zip` des releases et l'extraire dans `/home/USERNAME/.themes`.

## Coût et pièges
Gratuit, sous GPL-3.0. Dernier push il y a plus d'un an : la compatibilité avec les bureaux récents n'est pas documentée.

## Ce que ce n'est pas
Ce n'est pas un jeu d'icônes ni une transformation complète du bureau : seulement l'habillage des fenêtres et des widgets.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : c'est de la cosmétique de bureau, sans effet sur un travail data ou IA.

