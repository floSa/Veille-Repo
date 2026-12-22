---
schema: 1
depot: AntiMicroX/antimicrox
source_readme_sha: 2317a49781c28761
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# AntiMicroX/antimicrox

> Associe les boutons d'une manette à des touches, la souris ou des macros.

## Le problème
Beaucoup d'applications de bureau et de jeux ne gèrent pas la manette.

## Ce que ça fait vraiment
Mappe manettes vers clavier, souris, scripts et macros, avec plusieurs jeux de réglages.
Profils automatiques selon la fenêtre active (limité sous Wayland), configuration SDL2.
Pilotage partiel par D-Bus.

## Comment c'est branché
```mermaid
flowchart TD
  E1["sdleventreader.cpp"] --> E2["inputdaemon.cpp"]
  E2 --> M1["joystick.cpp"]
  M1 --> M3["joybutton.cpp"]
  U2["xmlconfigreader.cpp"] --> M1
  M3 --> O1["eventhandlerfactory.cpp"]
  O1 --> O2["uinputeventhandler.cpp"]
  O1 --> O3["winsendinputeventhandler.cpp"]
```

## Essayer
```bash
flatpak install flathub io.github.antimicrox.antimicrox
antimicrox --help
```

## Coût et pièges
Gratuit, GPL-3.0. Le projet cherche un mainteneur, et le paquet Flatpak peut mal marcher sous Wayland.

## Ce que ce n'est pas
Pas en développement actif : support limité, sans nouveautés prévues.
Pas documenté pour macOS.

## Alternatives
- antimicro : dépôts antérieurs, abandonnés, cités pour l'historique.

## Pour toi
À ignorer : confort de jeu ou d'accessibilité, hors de ton domaine.

