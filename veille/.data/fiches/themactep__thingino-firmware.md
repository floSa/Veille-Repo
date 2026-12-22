---
schema: 1
depot: themactep/thingino-firmware
source_readme_sha: debd0ef3af16f6e2
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# themactep/thingino-firmware

> Firmware libre pour caméras IP à SoC Ingenic, construit avec Buildroot.

## Le problème
Les firmwares d'origine sont fermés et dépendent souvent du fabricant.

## Ce que ça fait vraiment
Construit une image par caméra à partir des configurations, du noyau et des paquets.
Embarque interface web et streamer (prudynt ou raptor).
Branche stable et branche master expérimentale.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> CAM["configs/cameras"]
  CAM --> SOC["soc/ingenic"]
  MK --> PKG["package/"]
  PKG --> WEB["thingino-webui"]
  SOC --> KER["kernels/ingenic.mk"]
  KER --> BRD["board/"]
  OVL["overlay/"] --> BRD
```

## Essayer
```bash
git clone --recurse-submodules https://github.com/themactep/thingino-firmware
cd thingino-firmware
./build-container.sh
```

## Coût et pièges
Caméra compatible ; Podman ou Docker pour le build en conteneur. La branche master peut bloquer la caméra : accès UART recommandé.
Sauvegarder le firmware d'origine avant de flasher.

## Ce que ce n'est pas
Pas un firmware universel : réservé aux SoC pris en charge.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : intéressant pour une caméra locale alimentant un projet de vision, sans cloud fabricant.

