---
schema: 1
depot: ophub/fnnas
source_readme_sha: 15e746faf8a916d7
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

# ophub/fnnas

> Scripts construisant des images du système NAS FnNAS pour box TV Arm64.

## Le problème
Les box TV inutilisées sous Android ne peuvent pas servir de NAS telles quelles.

## Ce que ça fait vraiment
Reconstruit l'image officielle pour des puces Amlogic, Rockchip et Allwinner.
Installe sur eMMC, met à jour le noyau avec sauvegarde, et sauvegarde le système d'origine.
S'exécute en local ou via GitHub Actions.

## Comment c'est branché
```mermaid
flowchart TD
  SCR["make-fnnas"] --> PF["platform-files"]
  PF --> AM["amlogic"]
  PF --> RK["rockchip"]
  PF --> AW["allwinner"]
  RK2["rekernel"] --> SCR
  UPD["fnnas-update"] --> RK2
```

## Essayer
```bash
git clone --depth 1 https://github.com/ophub/fnnas.git
sudo ./renas -b s905x3 -k 6.18.18
fnnas-install
```

## Coût et pièges
Matériel compatible nécessaire ; sauvegarder l'eMMC avant d'écrire, sous peine de perdre la box.
L'image de base FnNAS est un produit tiers distinct des scripts.

## Ce que ce n'est pas
Pas le code source du système FnNAS.
La compatibilité dépend du modèle précis de carte.

## Alternatives
amlogic-s9xxx-armbian ou amlogic-s9xxx-openwrt pour installer Armbian ou OpenWrt sur les mêmes box.

## Pour toi
À ignorer : bricolage de NAS domestique, sans intérêt pour une plateforme MLOps.

