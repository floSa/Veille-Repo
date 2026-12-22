---
schema: 1
depot: zwave-js/zwave-js-ui
source_readme_sha: 8e9dd2b0ae8b71e0
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# zwave-js/zwave-js-ui

> **Un panneau de contrôle Z-Wave et une passerelle MQTT pour la domotique.**

## Le problème
Piloter et dépanner un réseau Z-Wave sans interface est laborieux.
Les appareils restent isolés du reste de la maison.

## Ce que ça fait vraiment
Ajoute, retire et configure les noeuds, met à jour leur firmware.
Publie les appareils vers un broker MQTT.
Affiche le maillage, les journaux et sauvegarde la mémoire du contrôleur.
S'intègre à Home Assistant, Domoticz, OpenHAB et d'autres.

## Comment c'est branché
```mermaid
flowchart TD
  A["api/app.ts"] --> Z["api/lib/ZwaveClient.ts"]
  A --> SM["api/lib/SocketManager.ts"]
  Z --> G["api/lib/Gateway.ts"]
  G --> M["api/lib/MqttClient.ts"]
  SM --> F["src/main.js"]
  F --> CP["src/views/ControlPanel.vue"]
  D["docker/Dockerfile"] --> A
```

## Essayer
Aucune commande documentée dans le README ; voir la documentation du projet.

## Coût et pièges
Il faut un contrôleur Z-Wave et, pour la passerelle, un broker MQTT.

## Ce que ce n'est pas
Ce n'est pas un système domotique complet avec automatisations avancées.
Il ne gère pas Zigbee ni d'autres protocoles radio.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf matériel Z-Wave chez toi, seul cas où il devient une source MQTT de données.

