---
schema: 1
depot: SpaceNeuroX/proxy-turn-vk-android
source_readme_sha: a09f97b15c667565
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers, compte à créer]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, dépend d'un SaaS, mainteneur unique]
verdict: ignorer
---

# SpaceNeuroX/proxy-turn-vk-android

> **VPN Android** vers son propre VPS à travers le relais TURN des appels VK.

## Le problème
Certains réseaux filtrent les connexions VPN directes.
L'application fait ressembler le trafic à un flux média d'appel WebRTC.

## Ce que ça fait vraiment
Crée un tunnel VPN système, chiffre le trafic, le relaie par le TURN de VK jusqu'à un serveur personnel.
Installe la partie serveur sur le VPS depuis l'onglet « Serveurs ».
`TunnelManager` lance le client Go, le serveur Go sort vers Internet via WireGuard.
Le projet dérive de WDTT, aujourd'hui archivé, et évolue séparément.

## Comment c'est branché
```mermaid
flowchart TD
  A["MainActivity.kt"] --> D["servers/DeployManager.kt"]
  A --> E["tunnel/TunnelManager.kt"]
  E --> F["tunnel/RawTunVpnService.kt"]
  E --> H["go_client/main.go"]
  H --> K["server/main.go"]
  K --> L["server/wireguard.go"]
  D --> K
```

## Essayer
Aucune commande documentée. Le README décrit : télécharger l'APK des Releases, ajouter le VPS, créer un profil, ajouter le hash d'appel VK.

## Coût et pièges
Un VPS à ta charge et un hash d'appel VK sont nécessaires.
Le détournement d'une infrastructure tierce peut être bloqué à tout moment et contrevenir aux conditions de VK ; documentation en russe.

## Ce que ce n'est pas
Pas un service VPN clé en main ni une garantie d'anonymat.
Pas la suite officielle de WDTT.

## Alternatives
Aucune nommée comme alternative dans le README ; WDTT, son origine, est archivé.

## Pour toi
Ignorer : outil de réseau mobile dépendant d'une infrastructure tierce, hors du périmètre data et MLOps et juridiquement incertain.

