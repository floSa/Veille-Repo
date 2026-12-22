---
schema: 1
depot: espressif/esp-csi
source_readme_sha: 4732003046ea6643
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# espressif/esp-csi

> **Exemples Espressif** pour capter l'état du canal Wi-Fi sur ESP32 et détecter présence ou mouvement.

## Le problème
Détecter une présence ou un geste sans caméra ni capteur porté demande des mesures radio fines.

## Ce que ça fait vraiment
Des exemples émettent et reçoivent des trames CSI (via routeur ou entre cartes), les analysent avec des scripts Python et montrent une détection d'activité.
Une démo offre entraînement sur place et suivi dans le navigateur, et un exemple envoie vers RainMaker.

## Comment c'est branché
```mermaid
flowchart TD
  SEND["csi_send"] --> RECV["csi_recv"]
  ROUT["csi_recv_router"] --> GTL["tools : analyse"]
  RECV --> GTL
  RECV --> CON["console_test"]
  CON --> WSD["wifi_sensing_demo"]
  CON --> RMK["connect_rainmaker"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au README de chaque exemple.

## Coût et pièges
Il faut des cartes ESP32 et ESP-IDF. Les antennes PCB sont directionnelles, et les tests se font de préférence sans personne autour.

## Ce que ce n'est pas
Ce n'est pas un produit de reconnaissance d'activité prêt à l'emploi : la précision dépend de l'environnement et n'est pas chiffrée.
Vie privée à prendre en compte pour toute détection de présence.

## Alternatives
- ESPectre : cité par le README, détection de mouvement avec intégration Home Assistant.

## Pour toi
À surveiller pour un projet d'apprentissage sur signaux : le CSI fournit des séries temporelles bon marché à classer, mais il faut du matériel.

