---
schema: 1
depot: mylinuxforwork/dotfiles
source_readme_sha: 47fc7adeec7d9594
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# mylinuxforwork/dotfiles

> **Configuration Hyprland** prête à l'emploi pour Arch, Fedora, Ubuntu et openSUSE Tumbleweed.

## Le problème
Monter un bureau en tuiles sous Wayland demande de configurer soi-même barre, lanceur, notifications et thèmes.

## Ce que ça fait vraiment
Installe un bureau Hyprland avec Quickshell, Waybar, Rofi, Kitty et SwayNC.
Génère un thème de couleurs adaptatif à partir du fond d'écran avec Matugen.
Ajoute des scripts d'outils, la mise en veille et le verrouillage.
Propose une version stable, une version continue et une ISO live.

## Comment c'est branché
```mermaid
flowchart TD
  INS["hyprland-dotfiles.dotinst"] --> SET["setup profils"]
  HYP["hyprland.lua"] --> QS["Quickshell shell.qml"]
  HYP --> WB["waybar"]
  WALL["ml4w-wallpaper"] --> MAT["matugen config.toml"]
  MAT --> TPL["templates"]
  TPL --> COL["colors"]
```

## Essayer
```bash
bash <(curl -s https://ml4w.com/os/stable)
bash <(curl -s https://ml4w.com/os/rolling)
```

## Coût et pièges
Le script distant modifie ta session : lire son contenu avant, ou tester avec l'ISO en machine virtuelle. L'installation sur disque depuis l'ISO est en bêta.

## Ce que ce n'est pas
Ce n'est pas une distribution complète au sens classique ni une configuration neutre : les choix de l'auteur s'imposent.

## Alternatives
- JaKooLit/Hyprland-Dots : autre configuration Hyprland, citée comme inspiration.
- prasanthrangan/hyprdots : autre base Hyprland citée comme inspiration.

## Pour toi
À ignorer pour le métier : confort de poste Linux seulement, sans effet sur tes projets data ou IA.

