---
schema: 1
depot: kiddin9/Kwrt
source_readme_sha: 281cae6f50749d59
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# kiddin9/Kwrt

> **Firmware OpenWrt personnalisé pour routeurs et cartes, avec extensions à la carte, en chinois.**

## Le problème
Compiler un OpenWrt avec les bonnes extensions pour sa carte est long.
Les greffons tiers sont dispersés.

## Ce que ça fait vraiment
Fournit des configurations de compilation fondées sur OpenWrt 25.12.
Un socle commun applique patchs et scripts, puis chaque cible ajoute sa configuration et ses arbres de périphériques.
Firmware minimal, personnalisable en ligne, avec un dépôt de plus de 1000 greffons tiers annoncé.

## Comment c'est branché
```mermaid
flowchart TD
  CC["devices/common/.config"] --> CD["devices/common/diy.sh"]
  CP["patches/feeds.patch"] --> CD
  CD --> MD["mediatek_filogic/diy.sh"]
  CD --> X8["x86_64/diy.sh"]
  CD --> RK["rockchip_armv8/diy.sh"]
  MD --> DTS["mediatek/dts"]
```

## Essayer
Aucune commande documentée dans le README : télécharger ou personnaliser un firmware sur openwrt.ai.

## Coût et pièges
Flasher un routeur peut le rendre inutilisable.
Les greffons viennent d'un dépôt tiers : la confiance repose sur le mainteneur.

## Ce que ce n'est pas
Pas le projet OpenWrt officiel.
Réglages pensés pour l'usage en Chine, documentation minimale.

## Alternatives
- openwrt/openwrt : la base officielle, sans greffons tiers.
- immortalwrt/immortalwrt : autre dérivé cité dans les remerciements.

## Pour toi
À ignorer : administration réseau domestique, et un firmware tiers peu documenté est un risque pour ton infrastructure.

