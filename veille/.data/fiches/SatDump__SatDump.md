---
schema: 1
depot: SatDump/SatDump
source_readme_sha: 704f997118da74ad
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# SatDump/SatDump

> **Logiciel** de réception et traitement de données satellites, pour radioamateurs et curieux de télédétection.

## Le problème
Passer d'un signal radio brut à des images satellites demande de chaîner démodulation, décodage et projection.

## Ce que ça fait vraiment
Traite des enregistrements (baseband, trames, symboles) ou un flux en direct depuis une SDR, selon des pipelines par satellite.
Interface graphique ou CLI ; disponible sous Windows, macOS, Linux, Android et Docker.
Les plugins ajoutent des sources SDR et la prise en charge de satellites.

## Comment c'est branché
```mermaid
flowchart TD
  cli["src-cli/main.cpp"] --> init["src-core/init.cpp"]
  ui["src-ui/backend.cpp"] --> iface["main_ui.cpp"]
  iface --> init
  pipes["resources/pipelines"] --> init
  init --> dsp["src-core/dsp"]
  init --> img["src-core/image"]
  init --> plug["plugins"]
```

## Essayer
```bash
git clone https://github.com/SatDump/SatDump.git
docker compose build --build-arg CMAKE_BUILD_PARALLEL_LEVEL=8
docker compose run --rm -it satdump
```
En CLI : `satdump pipeline metop_ahrpt baseband <fichier> <sortie> --samplerate 6e6 --baseband_format cs16`.

## Coût et pièges
Gratuit, GPL-3.0. Le direct exige une radio SDR (RTL-SDR, Airspy, HackRF) et une antenne.
La compilation Linux demande de nombreuses dépendances ; sur Raspberry Pi 3, limiter à un seul fil.

## Ce que ce n'est pas
Pas un service d'images satellites en ligne : tu captes ou fournis toi-même le signal.
Les builds MinGW ne sont pas pris en charge.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À suivre si tu veux produire tes propres données de télédétection ; sinon l'investissement matériel dépasse l'intérêt pour un travail ML.

