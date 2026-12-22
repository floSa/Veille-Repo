---
schema: 1
depot: ophub/amlogic-s9xxx-armbian
source_readme_sha: 9a727d7eaff06de4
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

# ophub/amlogic-s9xxx-armbian

> **Images Armbian pour box TV Amlogic, Rockchip et Allwinner**, pour les transformer en petits serveurs.

## Le problème
Les box TV Android inutilisées ne sont pas prises en charge officiellement par Armbian.

## Ce que ça fait vraiment
Reconstruit des images par carte, localement avec `rebuild` ou par GitHub Actions.
Commandes d'installation sur eMMC, de mise à jour du noyau, de sauvegarde du système d'origine et d'installation de logiciels.

## Comment c'est branché
```mermaid
flowchart TD
  COM["common-files"] --> ARM["Systeme Armbian"]
  AML["platform-files/amlogic"] --> ARM
  RK["platform-files/rockchip"] --> ARM
  AW["platform-files/allwinner"] --> ARM
  DIFF["different-files"] --> ARM
  ARM --> DEV["Appareil ARM"]
```

## Essayer
```bash
git clone --depth 1 https://github.com/ophub/amlogic-s9xxx-armbian.git
sudo ./rebuild -b s905x3 -k 6.6.12
armbian-install
```

## Coût et pièges
Mot de passe par défaut root / 1234 sur SSH : le changer tout de suite.
Flasher l'eMMC peut bloquer l'appareil ; sauvegarder avec `armbian-ddbr` avant.

## Ce que ce n'est pas
Ce n'est pas le projet Armbian officiel.
La prise en charge dépend du modèle exact de la carte.

## Alternatives
- ophub/amlogic-s9xxx-openwrt (nommé comme amlogic-s9xxx-openwrt) : pour un routeur plutôt qu'un serveur.
- ophub/fnnas : pour un usage NAS.

## Pour toi
À ignorer pour le métier : bricolage de homelab, sans GPU ni puissance pour des charges IA.

