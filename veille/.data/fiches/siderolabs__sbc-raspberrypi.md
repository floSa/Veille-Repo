---
schema: 1
depot: siderolabs/sbc-raspberrypi
source_readme_sha: 4eb8c458ad21f44d
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft, matière insuffisante]
verdict: surveiller
---

# siderolabs/sbc-raspberrypi

> **Overlay Talos Linux** pour construire des images Raspberry Pi et RevolutionPi.

## Le problème
Talos a besoin d'artefacts propres à chaque carte pour démarrer sur Raspberry Pi.

## Ce que ça fait vraiment
Assemble device tree, U-Boot et firmware par profil (Pi avant le 5, Pi 5, RevolutionPi).
Un installeur Go écrit `config.txt`, remplaçable ou complétable par options.

## Comment c'est branché
```mermaid
flowchart TD
  M["Makefile et Pkgfile"] --> P["profiles/rpi_5"]
  P --> I["installers/rpi_5/src/main.go"]
  I --> C["config.txt"]
  P --> U["artifacts/u-boot"]
  P --> F["raspberrypi-firmware"]
```

## Essayer
Aucune commande dans le README : il renvoie vers Image Factory et imager. Options :
```bash
configTxt
configTxtAppend
```

## Coût et pièges
Une carte compatible est nécessaire.
`configTxt` remplace tout le fichier : préférer `configTxtAppend` pour un ajout.

## Ce que ce n'est pas
Pas Talos ni une image prête à graver à lui seul.

## Alternatives
Non documenté.

## Pour toi
À surveiller si tu montes un cluster Kubernetes de Pi pour de l'edge MLOps ; sinon sans objet.

