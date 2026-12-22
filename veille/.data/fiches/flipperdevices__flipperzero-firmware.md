---
schema: 1
depot: flipperdevices/flipperzero-firmware
source_readme_sha: 424edcdfed69e00b
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# flipperdevices/flipperzero-firmware

> **Firmware officiel du Flipper Zero**, pour bricoleurs et développeurs d'applications sur cet appareil.

## Le problème
Sans sources, impossible de modifier ou d'étendre le comportement de l'appareil.

## Ce que ça fait vraiment
Fournit les services et applications embarqués, en C, au-dessus du noyau Furi.
L'API de stockage sérialise les accès à la carte SD, utilisés aussi par RPC et JavaScript.
L'outil `fbt` compile et flashe par USB ou sonde de débogage.

## Comment c'est branché
Vue limitée au stockage, d'après le diagramme fourni.
```mermaid
flowchart TD
  SET["storage_settings.c"] --> API["storage_external_api.c"]
  RPC["rpc_storage.c"] --> API
  JS["js_storage.c"] --> API
  API --> PR["storage_processing.c"]
  PR --> EXT["storages/storage_ext.c"]
  EXT --> SD["Carte SD"]
```

## Essayer
```bash
git clone --recursive https://github.com/flipperdevices/flipperzero-firmware.git
./fbt
./fbt flash_usb
```

## Coût et pièges
Code gratuit, GPL-3.0, mais il faut acheter l'appareil. Un flash raté se rattrape par les procédures de récupération documentées.

## Ce que ce n'est pas
Pas un firmware pour un autre matériel.
Beaucoup d'idées relèvent d'applications externes plutôt que du firmware.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, car c'est de l'embarqué sur un gadget précis, sans apport pour la data ou le MLOps.

