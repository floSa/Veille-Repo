---
schema: 1
depot: HyDE-Project/HyDE
source_readme_sha: 2f512144e0f24b40
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# HyDE-Project/HyDE

> **Scripts d'installation** d'un bureau Hyprland complet et thémé sur Arch Linux.

## Le problème
Configurer Hyprland, barre, lanceur, thèmes GTK et Qt à la main prend des heures.

## Ce que ça fait vraiment
install.sh installe les paquets listés, copie les configurations et règle SDDM et GRUB.
Détecte les cartes NVIDIA et installe le pilote DKMS.
Sauvegarde les fichiers remplacés dans ~/.config/cfg_backups.
Des thèmes s'ajoutent via themepatcher.

## Comment c'est branché
```mermaid
flowchart TD
  U["Utilisateur Arch"] --> I["Scripts/install.sh"]
  I --> P["pkg_core.lst, pkg_extra.lst"]
  I --> R["restore_cfg.sh"]
  R --> C["Configs/"]
  C --> B["cfg_backups"]
  T["themepatcher.sh"] --> C
```

## Essayer
```bash
sudo pacman -S --needed git base-devel
git clone --depth 1 https://github.com/HyDE-Project/HyDE ~/HyDE
cd ~/HyDE/Scripts
./install.sh
```

## Coût et pièges
Modifie GRUB ou systemd-boot, SDDM et pacman.conf : faire un point de restauration.
La mise à jour par git reset --hard efface les changements locaux du dépôt.

## Ce que ce n'est pas
Pas une distribution ni un paquet isolé : il entre en conflit avec un bureau existant.
Sous NixOS, c'est le projet séparé Hydenix.

## Alternatives
Hydenix : pour NixOS.

## Pour toi
Ignorer : habillage de bureau Linux, sans effet sur ton travail data et risqué sur un poste de production.

