---
schema: 1
depot: ophub/amlogic-s9xxx-openwrt
source_readme_sha: 382ca85b53e4a876
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# ophub/amlogic-s9xxx-openwrt

> **Fabrique d'images OpenWrt** pour boîtiers TV Amlogic, Rockchip et Allwinner transformés en routeurs.

## Le problème
Les boîtiers TV Android ne sont pas pris en charge tels quels par OpenWrt.
Il faut assembler noyau, u-boot et fichiers propres à chaque carte.

## Ce que ça fait vraiment
Le script `remake` complète un rootfs avec des fichiers communs, par plateforme et par carte.
Il produit des images, installables sur eMMC, avec mise à jour du noyau.
Une action GitHub permet de compiler sans machine locale.
Des commandes intégrées gèrent swap, sauvegarde de l'eMMC et écran LED.

## Comment c'est branché
```mermaid
flowchart TD
  CFG["config/openwrt_main/"] --> MR["remake"]
  CF["common-files/"] --> MR
  DF["different-files/"] --> MR
  PF["platform-files/"] --> MR
  ACT["action.yml"] --> MR
  MR --> DK["config/docker/Dockerfile"]
```

## Essayer
```bash
git clone --depth 1 https://github.com/ophub/amlogic-s9xxx-openwrt.git
sudo apt-get install -y $(cat make-openwrt/scripts/ubuntu2404-make-openwrt-depends)
sudo ./remake -b s905x3 -k 6.1.10
```

## Coût et pièges
Un boîtier compatible et, pour compiler en local, Ubuntu 24.04 avec sudo.
Identifiants par défaut `root` / `password` à changer ; sauvegarder l'eMMC Android avant installation.

## Ce que ce n'est pas
Pas le projet OpenWrt officiel.
Le noyau et u-boot viennent de dépôts externes, en partie dérivés des travaux d'unifreq.

## Alternatives
- unifreq/openwrt_packit : référence de la communauté, recommandée par le README.
- amlogic-s9xxx-armbian : si tu veux Armbian plutôt qu'un routeur.
- fnnas : si tu veux un système NAS.

## Pour toi
Ignorer pour le métier : c'est du bricolage réseau et matériel ; pour un petit nœud de calcul, Armbian serait plus pertinent.

