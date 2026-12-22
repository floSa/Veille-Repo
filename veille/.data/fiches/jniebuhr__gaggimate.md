---
schema: 1
depot: jniebuhr/gaggimate
source_readme_sha: a5cbb31a19a80f0b
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: payant
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# jniebuhr/gaggimate

> **Kit** électronique et firmware ajoutant des commandes connectées à une machine espresso Gaggia.

## Le problème
Une Gaggia d'origine n'affiche pas la température réelle et ne pilote ni durée ni pompe finement.

## Ce que ça fait vraiment
Firmware ESP32 qui régule la chaudière en PID, pilote pompe et vanne, et chronomètre l'extraction.
Écran LVGL, interface web reliée par WebSocket, arrêt automatique en cas de surchauffe.
Une simulation permet de tester sans matériel.

## Comment c'est branché
```mermaid
flowchart TD
  CTL["src/controller/main.cpp"] --> GMC["lib/GaggiMateController"]
  GMC --> PID["lib/NayrodPID"]
  CTL --> DSP["src/display"]
  CTL --> COM["lib/NanoPbComm"]
  COM --> WEB["web/src"]
  SIM["sim/main.cpp"] --> DSP
```

## Essayer
Aucune commande dans le README : kit sur la boutique, guide de montage sur gaggimate.eu.

## Coût et pièges
Il faut une machine Gaggia et acheter le kit. L'intervention touche un appareil sous secteur et sous pression.

## Ce que ce n'est pas
Pas un logiciel autonome : sans le matériel il ne fait rien d'utile.
Aucune licence déclarée, donc réutilisation non autorisée par défaut.

## Alternatives
Non documenté dans le README.

## Pour toi
À ignorer pour ton métier : c'est de l'embarqué pour machine à café, sans lien avec la data.

