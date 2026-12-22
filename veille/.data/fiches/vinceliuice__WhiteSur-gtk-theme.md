---
schema: 1
depot: vinceliuice/WhiteSur-gtk-theme
source_readme_sha: 1754731f22ede2a8
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# vinceliuice/WhiteSur-gtk-theme

> **Thème GTK** imitant macOS, pour les bureaux Linux.

## Le problème
Obtenir une apparence macOS sous Linux demande de retoucher de nombreux composants.

## Ce que ça fait vraiment
install.sh installe le thème avec variantes de couleurs, opacité et style.
tweaks.sh traite GDM, Firefox, Flatpak et Dash to Dock.
Une option écrase la configuration gtk-4.0 pour les applications libadwaita.

## Comment c'est branché
```mermaid
flowchart TD
  I["install.sh"] --> L["libs/"]
  I --> S["src/sass"]
  S --> T["Thèmes compilés"]
  A["src/assets"] --> T
  W["tweaks.sh"] --> O["src/other"]
```

## Essayer
```bash
git clone https://github.com/vinceliuice/WhiteSur-gtk-theme.git --depth=1
./install.sh
./install.sh -r
```

## Coût et pièges
Gratuit. Les réglages GDM exigent sudo.
Libadwaita : thème figé, qui ne suit plus le mode sombre.

## Ce que ce n'est pas
Pas un environnement de bureau ni un jeu d'icônes (dépôt séparé).

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : cosmétique de poste, sans effet sur le travail.

