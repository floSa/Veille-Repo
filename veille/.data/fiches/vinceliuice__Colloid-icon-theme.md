---
schema: 1
depot: vinceliuice/Colloid-icon-theme
source_readme_sha: c40fc5d3b8461e37
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# vinceliuice/Colloid-icon-theme

> **Thème d'icônes** et de curseurs pour bureaux Linux, avec variantes de couleurs.

## Le problème
Les icônes par défaut d'un bureau Linux ne s'accordent pas toujours avec la palette choisie.
Changer la couleur des dossiers à la main est fastidieux.

## Ce que ça fait vraiment
Un script copie le thème dans le répertoire d'icônes de l'utilisateur.
Des options choisissent le jeu de couleurs (nord, dracula, gruvbox, catppuccin, etc.), la couleur des dossiers et des variantes.
Des curseurs assortis sont construits à part.

## Comment c'est branché
```mermaid
flowchart TD
  TUI["tui_installer.sh"] --> INS["install.sh"]
  INS --> IDX["src/index.theme"]
  INS --> LNK["links/"]
  INS --> ALT["alternative/"]
  CB["cursors/build.sh"] --> CFG["cursors/src/config/"]
  CFG --> CD["cursors/dist-dark/"]
```

## Essayer
```bash
./install.sh
./install.sh -s nord -t teal
./install.sh -h
```

## Coût et pièges
Gratuit. Installation locale par défaut dans `$HOME/.local/share/icons`.

## Ce que ce n'est pas
Ni un thème de fenêtres ni un environnement de bureau. Rien pour Windows ou macOS.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer côté data et IA, car c'est purement esthétique et sans effet sur ton travail.

