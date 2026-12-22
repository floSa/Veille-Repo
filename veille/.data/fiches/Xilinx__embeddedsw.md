---
schema: 1
depot: Xilinx/embeddedsw
source_readme_sha: b2129db2b169f44a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# Xilinx/embeddedsw

> **Le logiciel embarqué autonome des puces Xilinx : pilotes, BSP et démarrage.**

## Le problème
Programmer un SoC ou FPGA sans pilotes ni code de démarrage oblige à tout écrire au niveau registre.

## Ce que ça fait vraiment
Regroupe les pilotes des IP, les paquets de support de carte et des services (systèmes de fichiers, sécurité).
Contient les applications de démarrage : FSBL, PMUFW, PLM.
Inclut des tiers comme FreeRTOS et lwIP.
Propose un outil MCAP sous Linux pour charger un second bitstream.

## Comment c'est branché
```mermaid
flowchart TD
  PY["scripts/pyesw"] --> BSP["lib/bsp"]
  CM["cmake/toolchainfiles"] --> BSP
  DRV["XilinxProcessorIPLib/drivers"] --> BSP
  BSP --> SRV["lib/sw_services"]
  SRV --> APP["lib/sw_apps"]
  TP["ThirdParty"] --> SRV
```

## Essayer
Aucune commande documentée dans le README ; la compilation est décrite dans les `Readme.txt` de chaque application.

## Coût et pièges
Il faut du matériel Xilinx et les outils Vitis.
Plusieurs licences selon les dossiers : lire `license.txt`.

## Ce que ce n'est pas
Ce n'est ni une distribution Linux ni un outil de synthèse FPGA.
Ce n'est pas une bibliothèque d'inférence.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu déploies sur carte Zynq ou Versal, car c'est du firmware bas niveau.

