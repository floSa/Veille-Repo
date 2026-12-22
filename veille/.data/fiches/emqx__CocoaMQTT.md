---
schema: 1
depot: emqx/CocoaMQTT
source_readme_sha: 26d66b344e7551c1
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# emqx/CocoaMQTT

> **Client MQTT 3.1.1 et 5.0** en Swift pour iOS, macOS, tvOS et visionOS.

## Le problème
Une application Apple qui échange des messages avec un broker doit gérer trames, TLS, reconnexion et WebSocket.

## Ce que ça fait vraiment
La bibliothèque encode et décode les paquets, gère keep-alive et reconnexion, et transporte en TCP ou WebSocket.
Le TLS couvre les autorités privées et le mutual TLS. La branche 2.x est en support long, la 3 se développe sur `master`.

## Comment c'est branché
```mermaid
flowchart TD
  C["CocoaMQTT5.swift"] --> S["CocoaMQTTSocket.swift"]
  C --> W["CocoaMQTTWebSocket.swift"]
  S --> R["CocoaMQTTReader.swift"]
  W --> R
  R --> F["Frame.swift"]
  C --> K["KeepAliveController"]
```

## Essayer
```bash
pod install
cd Examples
```

## Coût et pièges
Il faut un broker MQTT et Xcode.
La limite de 1 Mio par message WebSocket est à relever, et CocoaPods ne marche pas sur visionOS.

## Ce que ce n'est pas
Ce n'est pas un broker ni une bibliothèque multiplateforme hors Apple.
La licence est à lire, car GitHub ne l'identifie pas.

## Alternatives
Non documenté : le README ne cite que ses dépendances.

## Pour toi
À ignorer pour un profil data, sauf si tu écris une application Apple qui consomme des flux IoT, auquel cas la gestion TLS est documentée.

