---
schema: 1
depot: torvalds/GuitarPedal
source_readme_sha: ab65cefd82e2a21a
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# torvalds/GuitarPedal

> **Pédale de guitare** numérique à effets logiciels, avec matériel KiCad et éditeur web, pour bricoleurs.

## Le problème
Une pédale sans écran est difficile à régler, et une pédale à écran devient pénible à piloter avec deux boutons.

## Ce que ça fait vraiment
Firmware sur RP2354A avec codec TI : une vingtaine d'effets routables dans l'ordre choisi, huit scènes en mémoire.
Une page web règle la pédale en MIDI USB ou Bluetooth ; elle se construit à partir de la description envoyée par le matériel.
Le banc de test compile le même code audio sur ton ordinateur.

## Comment c'est branché
```mermaid
flowchart TD
  AU["Audio/biquad.h"] --> EF["Effects/signal_chain.h"]
  EF --> PED["Firmware/pedal.c"]
  PED --> USB["usb-device.c"]
  USB --> MID["midi/midi.h"]
  MID --> APP["WebMIDI/app.js"]
  EF --> VAL["Validation/bench"]
  PCB["pedal.kicad_pcb"] --> PED
```

## Essayer
```bash
git clone https://github.com/torvalds/GuitarPedal.git
cd GuitarPedal
echo unified > board.local
make prep
make
make check
```

## Coût et pièges
Gratuit, GPL-2.0, mais la carte est à fabriquer. Chaîne ARM croisée requise ; le SDK Nordic pèse environ 7,5 Go.
Compilation éprouvée sous Linux seulement.

## Ce que ce n'est pas
Pas un produit commercial prêt à brancher.
La prise d'expression est lue mais n'agit encore sur rien.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À lire pour la méthode : un banc qui teste le vrai code embarqué avec des mesures est un modèle, même hors audio.

