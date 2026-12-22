---
schema: 1
depot: YuanDevTeam/OneXray
source_readme_sha: 70d5fae50dc2384f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# YuanDevTeam/OneXray

> **Client Xray multiplateforme** pour téléphones et ordinateurs, avec tes propres serveurs.

## Le problème
Utiliser Xray sans interface oblige à écrire la configuration à la main.

## Ce que ça fait vraiment
Il importe liens de partage, JSON Xray et abonnements, groupe et teste les serveurs.
Routage intelligent ou personnalisé, et JSON brut.
Code Dart, ponts natifs et bibliothèque libXray pour le cœur.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> PAG["lib/pages"]
  PAG --> SRV["lib/service"]
  SRV --> COR["lib/core"]
  SRV --> PIG["pigeon/message.dart"]
  PIG --> SW["PacketTunnelProvider"]
  COR --> CH["libXray.h"]
```

## Essayer
Aucune commande dans le README : passer par les boutiques d'applications, ou les paquets Linux et installateurs des Releases.

## Coût et pièges
Gratuit, GPL-3.0. Serveurs ou abonnement à fournir toi-même.
La légalité d'usage d'un proxy dépend du pays.

## Ce que ce n'est pas
Ce n'est pas un VPN ni un fournisseur de serveurs.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car c'est un client réseau personnel sans rapport avec ton métier.

