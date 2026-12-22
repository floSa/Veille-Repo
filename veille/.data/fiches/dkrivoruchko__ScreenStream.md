---
schema: 1
depot: dkrivoruchko/ScreenStream
source_readme_sha: cb42ee4ae3cf93a6
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# dkrivoruchko/ScreenStream

> **Application Android** qui diffuse écran et audio vers un navigateur ou un client RTSP.

## Le problème
Montrer l'écran d'un téléphone à distance demande souvent câble ou outil propriétaire.

## Ce que ça fait vraiment
Trois modes : MJPEG local sans internet, WebRTC chiffré via screenstream.io, RTSP en H.264/H.265.
La capture passe par MediaProjection.
La version Play Store contient des publicités ; F-Droid n'en a pas mais n'offre pas WebRTC.

## Comment c'est branché
```mermaid
flowchart TD
  A["app/src"] --> S["screen-capture-engine"]
  A --> C["streaming/core"]
  S --> M["streaming/mjpeg"]
  S --> R["streaming/rtsp"]
  S --> W["streaming/webrtc"]
  W --> WR["webrtc-runtime"]
```

## Essayer
Aucune commande documentée : installer depuis Play Store ou F-Droid.

## Coût et pièges
Android 7+.
En MJPEG, le PIN est optionnel et il n'y a pas de chiffrement ; la bande passante mobile peut vite s'épuiser.

## Ce que ce n'est pas
Ce n'est pas un outil de prise de contrôle à distance : il diffuse seulement.

## Alternatives
MediaMTX n'est pas un remplaçant mais le serveur RTSP nécessaire au mode client.

## Pour toi
À surveiller pour transformer un vieux téléphone en source RTSP d'un prototype de vision.

