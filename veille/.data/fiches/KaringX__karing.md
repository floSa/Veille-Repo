---
schema: 1
depot: KaringX/karing
source_readme_sha: 2780cd1ee5798f7e
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# KaringX/karing

> **Interface Flutter** pour le cœur proxy sing-box, sur mobile et ordinateur.

## Le problème
Configurer sing-box et ses règles de routage à la main sur plusieurs appareils est laborieux.

## Ce que ça fait vraiment
Il importe des profils Clash, V2Ray, sing-box, Shadowsocks ou des abonnements.
Des règles de routage embarquées choisissent les nœuds, avec un mode débutant.
La synchronisation passe par iCloud, réseau local, WebDAV ou ZIP.
Le tunnel est exécuté par du code natif de chaque plateforme.

## Comment c'est branché
```mermaid
flowchart TD
  MN["lib/main.dart"] --> HS["home_screen.dart"]
  HS --> BIZ["app/modules/biz.dart"]
  BIZ --> ST["local_storage"]
  BIZ --> RU["assets/datas"]
  BIZ --> AN["MainChannelManager.kt"]
  BIZ --> IOS["PacketTunnelProvider.swift"]
```

## Essayer
```bash
brew install karing
```

## Coût et pièges
L'application ne fournit pas de nœuds : il faut un abonnement. Le README fait la publicité de fournisseurs VPN payants.

## Ce que ce n'est pas
Pas un service VPN.
Le support de `clash.meta` n'est que partiel.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : un client proxy n'a pas d'usage data ou IA et sa licence est à éclaircir.

