---
schema: 1
depot: socketio/socket.io-client-swift
source_readme_sha: 1f149585322ff9be
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier, dernier commit ancien]
verdict: ignorer
---

# socketio/socket.io-client-swift

> **Client Socket.IO** en Swift pour applications iOS et macOS.

## Le problème
Dialoguer en temps réel avec un serveur Socket.IO demande de gérer protocole, reconnexion et acquittements.

## Ce que ça fait vraiment
Se connecte à des serveurs Socket.IO 2.0 à 4.x, en polling ou WebSocket, avec TLS et binaire.
`SocketManager` crée les sockets nommés et partage le moteur de transport.
Événements et acquittements avec délai d'expiration.

## Comment c'est branché
```mermaid
flowchart TD
  mgr["SocketManager.swift"] --> cli["SocketIOClient.swift"]
  mgr --> eng["SocketEngine.swift"]
  eng --> poll["SocketEnginePollable.swift"]
  eng --> ws["SocketEngineWebsocket.swift"]
  eng --> parse["SocketParsable.swift"]
  cli --> ack["SocketAckManager.swift"]
```

## Essayer
```bash
carthage update --platform ios,macosx
pod install
```

## Coût et pièges
Swift 4 ou 5 et Xcode. Aucun push depuis octobre 2024 ; vérifier la compatibilité avec ton Xcode.

## Ce que ce n'est pas
Ce n'est ni un serveur ni un client WebSocket générique.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : brique cliente pour applications Apple, hors périmètre data.

