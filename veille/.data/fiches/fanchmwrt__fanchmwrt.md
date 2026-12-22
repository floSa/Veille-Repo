---
schema: 1
depot: fanchmwrt/fanchmwrt
source_readme_sha: 12ab29a1eff8245d
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier, licence à clauses commerciales]
verdict: ignorer
---

# fanchmwrt/fanchmwrt

> **Système de routeur dérivé d'OpenWrt avec pare-feu et contrôle parental.**

## Le problème
OpenWrt seul ne fournit pas d'emblée les fonctions de pare-feu et de contrôle parental que ce projet ajoute.

## Ce que ça fait vraiment
Fork d'OpenWrt incluant des fonctions de pare-feu.
Des micrologiciels prêts à flasher sont proposés pour plusieurs appareils sur le site du projet.
La compilation pour d'autres modèles suit la procédure OpenWrt.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> TLS["tools"]
  TLS --> TC["toolchain/gcc"]
  FEED["feeds.conf.default"] --> PKG["package/network"]
  MK --> PKG
  PKG --> KER["package/kernel"]
  MK --> TGT["target/linux"]
```

## Essayer
```bash
./scripts/feeds update -a
./scripts/feeds install -a
make menuconfig
make
```

## Coût et pièges
Gratuit, Ubuntu 22 recommandé avec la chaîne de compilation OpenWrt. Le code de contrôle parental est réservé à un usage personnel : interdit dans un routeur commercial ou pour le compte d'une société.

## Ce que ce n'est pas
Ce n'est pas un projet librement réutilisable en produit. L'adjectif « entreprise » du README n'est étayé par aucune documentation ici.

## Alternatives
- openwrt/openwrt : le projet amont, sans les ajouts ni leurs restrictions.

## Pour toi
Ignorer, car c'est de l'infrastructure réseau domestique avec des restrictions de licence.

