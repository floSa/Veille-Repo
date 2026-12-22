---
schema: 1
depot: dikeckaan/mu300-linux
source_readme_sha: 51cd96ba64b68a5f
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# dikeckaan/mu300-linux

> **Installeur Linux** pour routeurs 5G de poche ZTE, transformés en petits serveurs.

## Le problème
Ces routeurs contiennent un modem 5G, du stockage et du Wi-Fi, mais restent fermés sous Android.
Un équivalent assemblé autour d'un Raspberry Pi est encombrant.

## Ce que ça fait vraiment
Il installe Ubuntu ou OpenWrt à côté d'Android, avec SSH, hotspot, Bluetooth, GPU et modem.
Trois noyaux sont proposés, Docker est prêt sous Ubuntu et un échec répété du démarrage ramène à Android.
`uninstall.sh` remet tout en place.

## Comment c'est branché
```mermaid
flowchart TD
  KER["kernel/build-all.sh"] --> BOOT["build-boot-image.py"]
  BOOT --> INS["install.sh"]
  OW["openwrt/build-rootfs.sh"] --> INS
  UBU["rootfs/assemble.sh"] --> INS
  GUI["gui/mu300-gui.py"] --> INS
  TST["tests/"] --> INS
```

## Essayer
```bash
tools/backup-device.sh
./install.sh --check
./install.sh
```

## Coût et pièges
Il faut l'appareil, rooté au préalable, et un ordinateur avec `adb`. Risque de brique ou d'effacement, surtout sur le modèle 32 Go. Des mots de passe par défaut reviennent après réinitialisation physique.

## Ce que ce n'est pas
Ni un produit ni un outil de root. Pas de sortie écran, et environ 1,4 Go de RAM seulement.

## Alternatives
Aucune citée comme alternative ; le travail de kanoqwq est crédité comme contribution.

## Pour toi
À surveiller si tu veux un nœud de calcul nomade ou de collecte en 5G, mais la mémoire exclut les modèles locaux sérieux.

