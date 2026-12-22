---
schema: 1
depot: openwrt/packages
source_readme_sha: 8b81c7941f2ae231
ecrite_le: 2026-12-22
nature: liste
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# openwrt/packages

> **Dépôt communautaire de recettes de compilation** de paquets pour le système de routeurs OpenWrt.

## Le problème
Porter soi-même applications et bibliothèques sur un routeur demande des correctifs et des réglages répétés.

## Ce que ça fait vraiment
Chaque dossier contient un `Makefile`, des options et des correctifs.
Le flux se superpose au buildroot OpenWrt ; les paquets précompilés s'installent avec opkg.
Catégories : réseau, administration, langages, bibliothèques, multimédia, son, noyau.

## Comment c'est branché
```mermaid
flowchart TD
  RD["CONTRIBUTING.md"] --> NET["net/"]
  NET --> LIBS["libs/"]
  ADM["admin/"] --> LIBS
  LANG["lang/"] --> LIBS
  DEV["devel/"] --> LANG
  MM["multimedia/"] --> LIBS
  KER["kernel/"] --> NET
```

## Essayer
```bash
./scripts/feeds update packages
./scripts/feeds install -a -p packages
```

## Coût et pièges
Suppose un buildroot OpenWrt déjà installé. Plus de mille issues ouvertes au catalogue.

## Ce que ce n'est pas
Pas le système OpenWrt lui-même, seulement un flux de paquets.
La qualité dépend des mainteneurs de chaque paquet.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Utile seulement si tu déploies de l'inférence ou de la collecte sur un routeur, ce qui est rare.

