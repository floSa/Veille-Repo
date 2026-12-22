---
schema: 1
depot: earlephilhower/arduino-pico
source_readme_sha: d3c29cb2fe74c952
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# earlephilhower/arduino-pico

> **Cœur Arduino pour toutes les cartes Raspberry Pi Pico RP2040 et RP2350.**

## Le problème
Programmer un Pico avec le SDK brut est plus ardu qu'avec Arduino.
L'écosystème de bibliothèques Arduino resterait alors hors d'atteinte.

## Ce que ça fait vraiment
Il porte l'API Arduino sur ARM et RISC-V avec le SDK Pico et une toolchain GCC.
WiFi, Bluetooth, Ethernet, TLS, mises à jour OTA, LittleFS, FreeRTOS et double cœur.
Les PIO génèrent servos, sons, I2S et ports série logiciels sans gigue.

## Comment c'est branché
```mermaid
flowchart TD
  bt["boards.txt"] --> co["cores/rp2040"]
  pt["platform.txt"] --> co
  bt --> va["variants/"]
  co --> li["libraries/"]
  tl["tools/libpico"] --> lb["lib/"]
  lb --> co
```

## Essayer
```bash
mkdir -p ~/Arduino/hardware/pico
git clone https://github.com/earlephilhower/arduino-pico.git ~/Arduino/hardware/pico/rp2040
cd ~/Arduino/hardware/pico/rp2040
git submodule update --init --recursive
cd tools
python3 ./get.py
```

## Coût et pièges
Il faut une carte Pico ; les versions Flatpak et Windows Store d'Arduino gênent la détection.
Cœur sous LGPL, avec de nombreux composants à licences diverses.

## Ce que ce n'est pas
Ce n'est pas le SDK officiel ni l'IDE Arduino.
Ce n'est pas un cadre de modèles embarqués.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : bonne base pour prototyper un capteur qui alimente une chaîne de données, à activer seulement si tu fais de l'embarqué.

