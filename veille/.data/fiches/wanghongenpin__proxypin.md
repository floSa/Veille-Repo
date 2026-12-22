---
schema: 1
depot: wanghongenpin/proxypin
source_readme_sha: 68afb5bf2ca3f64f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# wanghongenpin/proxypin

> **Capture et inspection** du trafic HTTP(S) sur ordinateur et mobile, pour déboguer.

## Le problème
Voir ce qu'une application mobile envoie vraiment demande de configurer un proxy à la main.

## Ce que ça fait vraiment
Capture le trafic via un VPN local, avec liaison des appareils par code QR.
Filtre, cherche, réécrit, bloque ou simule des réponses, avec scripts JavaScript.
Historique et export HAR.

## Comment c'est branché
```mermaid
flowchart TD
  APP["plugin VPN Android"] --> SVC["ProxyVpnService.kt"]
  SVC --> MGR["ConnectionManager.kt"]
  MGR --> IO["SocketNIODataService"]
  IO --> W["ClientPacketWriter.kt"]
  IOS["PacketTunnelProvider"] --> H["ConnectionHandler.swift"]
```

## Essayer
Aucune commande documentée ; télécharger depuis les releases, l'App Store ou Google Play.

## Coût et pièges
Gratuit. Sur Mac, autoriser manuellement l'application non signée. L'inspection HTTPS donne accès à des données sensibles : n'analyser que ton propre trafic.

## Ce que ce n'est pas
Pas un VPN de confidentialité.
Le README ne décrit pas l'installation du certificat.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : pratique pour déboguer les appels API d'une application mobile.

