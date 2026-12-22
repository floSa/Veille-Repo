---
schema: 1
depot: vernesong/OpenClash
source_readme_sha: 4d44d17716627a87
ecrite_le: 2026-12-22
nature: extension
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# vernesong/OpenClash

> **Client proxy Mihomo** avec interface LuCI, pour propriétaires de routeurs OpenWrt.

## Le problème
Configurer un proxy à règles sur un routeur à la main est laborieux.
Chaque appareil devrait sinon être réglé séparément.

## Ce que ça fait vraiment
Installe le client Mihomo (Clash) sur OpenWrt avec une interface web LuCI.
Gère Shadowsocks, ShadowsocksR, VMess, Trojan, Snell et une politique de routage par règles.
Intègre des panneaux de contrôle tiers et un éditeur.

## Comment c'est branché
```mermaid
flowchart TD
  M["luci-app-openclash/Makefile"] --> L["luasrc interface LuCI"]
  M --> R["root fichiers déployés"]
  PO["po traductions"] --> T2["tools/po2lmo"]
  T2 --> L
  T3["tools/codemirror"] --> R
```

## Essayer
```bash
make package/luci-app-openclash/luci-app-openclash/compile V=99
make menuconfig
```

## Coût et pièges
Routeur OpenWrt obligatoire et nombreuses dépendances système, dont ruby et des modules noyau.
Les paquets IPK et APK se téléchargent aussi directement. Documentation surtout en chinois.

## Ce que ce n'est pas
Pas un service de proxy : il faut apporter ses propres serveurs.
Pas utilisable hors OpenWrt.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : configuration réseau domestique, hors périmètre data et MLOps.

