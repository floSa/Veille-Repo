---
schema: 1
depot: meshcore-dev/MeshCore
source_readme_sha: 11c549615bd985a2
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# meshcore-dev/MeshCore

> Bibliothèque C++ de routage maillé multi-saut sur LoRa, pour projets embarqués hors réseau.

## Le problème
Communiquer sans internet ni réseau mobile au-delà de la portée d'une seule radio.

## Ce que ça fait vraiment
Relaie les paquets de nœud en nœud avec un nombre de sauts limité.
Rôles fixes : Companion (ne répète pas), Repeater, Room Server ; exemples de chat et de capteur.
Firmware précompilé à flasher et clients web, mobiles, Node et Python.

## Comment c'est branché
```mermaid
flowchart TD
  client(("Mesh client")) -.-> serial["Serial / BLE / Wi-Fi"]
  mesh["Mesh.cpp"] --> disp["Dispatcher.cpp"]
  mesh --> pool["Packet queues"]
  mesh --> tables["SimpleMeshTables.h"]
  mesh --> routing["RoutingPolicy.h"]
  bridges["BridgeBase.cpp"] -.-> lora["Radio drivers"]
```

## Essayer
```bash
pio test --environment native --verbose
```
Pour l'usage, flasher un appareil depuis https://meshcore.io/flasher.

## Coût et pièges
Gratuit, MIT, mais il faut du matériel LoRa (Heltec, RAK). Développement via PlatformIO ; 939 issues ouvertes.

## Ce que ce n'est pas
Pas un réseau haut débit ni un équivalent d'internet.
Des fonctions du protocole V2, dont le nouveau chiffrement, sont encore en discussion.

## Alternatives
Meshtastic et Reticulum sont cités, sans dépôt donné.

## Pour toi
À surveiller seulement pour de l'IoT de terrain : collecte de capteurs sans réseau, sinon hors sujet.

