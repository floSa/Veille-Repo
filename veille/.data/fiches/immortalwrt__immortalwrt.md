---
schema: 1
depot: immortalwrt/immortalwrt
source_readme_sha: 5448f6158691848b
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# immortalwrt/immortalwrt

> **Fork d'OpenWrt** pour routeurs, avec plus d'appareils, de paquets et d'optimisations.

## Le problème
Les firmwares constructeur sont fermés, et l'amont OpenWrt refuse certaines modifications.

## Ce que ça fait vraiment
Fournit des images de firmware prêtes et un système de build qui compile chaîne croisée, noyau et paquets.
Des feeds ajoutent les paquets, installés via opkg ; LuCI offre l'interface web.
La localisation vise les utilisateurs de Chine continentale.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> TOOLS["tools/"]
  TOOLS --> TC["toolchain/"]
  TC --> LINUX["target/linux"]
  FEEDS["feeds.conf.default"] --> PKG["package/"]
  PKG --> IMG["scripts/ images"]
  LINUX --> IMG
```

## Essayer
```bash
./scripts/feeds update -a
./scripts/feeds install -a
make menuconfig
make
```

## Coût et pièges
Au moins 4 Go de RAM et 25 Go de disque, Debian 11 de préférence, jamais en root.
Mot de passe par défaut vide sur `192.168.1.1` : le changer aussitôt.

## Ce que ce n'est pas
Pas OpenWrt officiel : il inclut des bricolages non acceptés en amont, et flasher peut bloquer un appareil.

## Alternatives
OpenWrt : l'amont, sans ces modifications.

## Pour toi
À ignorer, car un firmware de routeur ne touche pas au travail data ou MLOps.

