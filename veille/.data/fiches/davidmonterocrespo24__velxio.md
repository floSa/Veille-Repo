---
schema: 1
depot: davidmonterocrespo24/velxio
source_readme_sha: fcb356eb24096de8
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique, dépend d'un SaaS]
verdict: surveiller
---

# davidmonterocrespo24/velxio

> **Simulateur de cartes et circuits dans le navigateur**, pour prototyper de l'embarqué sans matériel.

## Le problème
Tester un programme Arduino ou ESP32 impose d'acheter, câbler et flasher le matériel.

## Ce que ça fait vraiment
Éditeur, compilation et émulation de processeur avec composants virtuels, instruments et WiFi simulé.
Arduino C++, MicroPython, ESP-IDF.
L'auto-hébergement couvre AVR, Pico et ESP32 ; STM32 et Raspberry Pi restent en ligne.

## Comment c'est branché
```mermaid
flowchart TD
  FS["frontend/src/"] --> MA["backend/app/main.py"]
  MCP["mcp_server.py"] --> MA
  VSC["vscode-extension"] --> MA
  DK["Dockerfile.standalone"] --> FS
  DK --> MA
  MA --> BI["board-indexes/"]
```

## Essayer
```bash
git clone https://github.com/davidmonterocrespo24/velxio.git
cd velxio
docker compose up -d --build
```

## Coût et pièges
Gratuit en auto-hébergé ; certaines cartes en bureau demandent un plan payant. Le README annonce une licence AGPL, à vérifier. Actualités distantes désactivables par `VELXIO_NEWS=off`.

## Ce que ce n'est pas
Pas un substitut aux essais sur matériel réel, et l'image locale n'offre pas tout le catalogue.

## Alternatives
- Wokwi : le simulateur qui l'a inspiré.

## Pour toi
À garder si tu touches à l'embarqué ou à l'IoT collecteur de données ; sans ce besoin, rien à en tirer.

