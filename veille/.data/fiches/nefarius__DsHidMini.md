---
schema: 1
depot: nefarius/DsHidMini
source_readme_sha: a107582e4bc96b85
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# nefarius/DsHidMini

> **Pilote** Windows exposant les manettes DualShock 3 et adaptateurs PS1/PS2 comme périphériques HID.

## Le problème
Windows ne prend pas correctement en charge la DualShock 3.

## Ce que ça fait vraiment
Pilote en mode utilisateur, USB et Bluetooth (avec BthPS3), à modes multiples : DirectInput, XInput, DualShock 4. Gère vibrations, LED et capteurs de mouvement, configurés par ControlApp.

## Comment c'est branché
```mermaid
flowchart TD
  APP["ControlApp"] --> SDK["SDK IPC"]
  SDK --> D["driver/"]
  INC["include Ds3Types.h"] --> D
  X["XInputBridge"] --> D
  S["setup MSI"] --> D
```

## Essayer
```bash
.\build.cmd Compile
```
Pour l'utiliser, prendre l'installateur dans les Releases.

## Coût et pièges
Gratuit, Windows 10/11 seulement. L'auteur signale des sites frauduleux : se limiter au dépôt et à nefarius.at.

## Ce que ce n'est pas
Ni un produit Sony ni un émulateur. Le Bluetooth demande BthPS3 en plus.

## Alternatives
ScpToolkit, FireShock : projets apparentés cités par l'auteur.

## Pour toi
À ignorer : utile pour jouer avec une vieille manette, sans usage data ou IA.

