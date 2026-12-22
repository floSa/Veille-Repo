---
schema: 1
depot: greatscottgadgets/hackrf
source_readme_sha: dd72fde6951b106f
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: payant
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# greatscottgadgets/hackrf

> **Conception matérielle et logiciels de HackRF, radio logicielle libre à bas coût.**

## Le problème
Expérimenter sur les signaux radio demandait du matériel spécialisé et fermé.

## Ce que ça fait vraiment
Fournit les plans de la carte, le firmware USB, la logique programmable, la bibliothèque `libhackrf` et des outils hôtes comme `hackrf_transfer` et `hackrf_sweep` pour capter, émettre et balayer des fréquences.

## Comment c'est branché
```mermaid
flowchart TD
  tools["hackrf-tools"] --> lib["hackrf.c"]
  lib --> usb["hackrf_usb.c"]
  usb --> trx["usb_api_transceiver.c"]
  trx --> sgpio["sgpio.c"]
  trx --> rf["rf_path.c"]
  sgpio --> fpga["standard.py"]
  rf --> hw["hardware/hackrf-one"]
```

## Essayer
Aucune commande d'utilisation dans le README. Pour la documentation :
```bash
sudo apt install latexmk texlive-latex-extra
make latexpdf
```

## Coût et pièges
Il faut acheter ou fabriquer le matériel. L'émission radio est réglementée. Support technique annoncé sous deux semaines. GPL-2.0.

## Ce que ce n'est pas
Pas un logiciel utilisable sans la carte, ni un récepteur grand public prêt à l'emploi.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf projet de traitement du signal radio, où il servirait à constituer des jeux de données.

