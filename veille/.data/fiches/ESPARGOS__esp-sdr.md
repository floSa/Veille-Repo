---
schema: 1
depot: ESPARGOS/esp-sdr
source_readme_sha: 2a453bba6194d337
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: [licence copyleft]
verdict: surveiller
---

# ESPARGOS/esp-sdr

> **Firmware** transformant une carte ESP32 en récepteur radio logiciel, pour bidouilleurs et chercheurs.

## Le problème
Capturer des signaux I/Q demande d'ordinaire un matériel SDR dédié.

## Ce que ça fait vraiment
Il lit, par un chemin de débogage non documenté, les échantillons du récepteur Wi-Fi/Bluetooth.
Toutes les puces font des captures en rafale et des FFT embarquées de 256 à 2048 points.
L'ESP32-S3 diffuse un flux décimé continu ; la version S31, expérimentale, monte jusqu'à 40 MS/s en Ethernet.
Un protocole texte avec CRC32 pilote la carte en USB ou UART.

## Comment c'est branché
```mermaid
flowchart TD
  T["main/targets receiver.c"] --> R["ring_capture.c"]
  R --> S["spectrum.c"]
  S --> B["burst_serial.c"]
  C["rx_recalibration.c"] --> R
  S31["esp32s31 streaming"] --> B
  F["firmware-targets.json"] --> P["tools/build_firmware.py"]
```

## Essayer
```bash
idf.py -B build-s3 -DIDF_TARGET=esp32s3 -DSDKCONFIG=build-s3/sdkconfig -DSDKCONFIG_DEFAULTS=sdkconfig.defaults.esp32s3 build
idf.py -B build-s3 -p /dev/ttyACM0 flash
python3 -m unittest discover -s tests
```
Sans compiler : flasher depuis l'installeur web puis ouvrir le visualiseur.

## Coût et pièges
Une carte ESP32 et une alimentation correcte. ESP-IDF est épinglé à un commit précis. Une partie du firmware est générée par IA.

## Ce que ce n'est pas
Pas un émetteur : réception seule. Les captures en rafale et les spectres n'analysent qu'une partie du signal, sauf le mode continu à bas débit.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À surveiller si tu veux des données radio pour un projet de classification de signaux à bas coût ; sinon hors sujet.

