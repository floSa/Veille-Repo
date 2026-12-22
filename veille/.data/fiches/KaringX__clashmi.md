---
schema: 1
depot: KaringX/clashmi
source_readme_sha: 09aebeb1841c8531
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

# KaringX/clashmi

> **Interface Flutter pour le proxy mihomo**, sur mobile et bureau, à destination des utilisateurs d'abonnements proxy.

## Le problème
Le noyau mihomo se configure en YAML et n'offre pas d'interface confortable sur téléphone.

## Ce que ça fait vraiment
Embarque le noyau mihomo et un panneau web zashboard.
Les écrans pilotent les profils, qui parlent à l'API HTTP du noyau ; `vpn_service.dart` active le tunnel par le code natif de chaque plateforme.
Disponible sur iOS, macOS, Android, Windows et Linux.

## Comment c'est branché
```mermaid
flowchart TD
  SCR["home_screen.dart"] --> MOD["profile_manager.dart"]
  MOD --> CLASH["clash_http_api.dart"]
  SCR --> VPN["vpn_service.dart"]
  VPN --> AND["Android Kotlin"]
  VPN --> IOS["PacketTunnelProvider.swift"]
  IOS --> CORE["noyau mihomo"]
  CLASH --> CORE
```

## Essayer
```bash
brew install clash-mi
```

## Coût et pièges
L'application est gratuite, mais il faut un abonnement ou un serveur proxy à soi.
Le README affiche de la publicité pour des fournisseurs tiers, à évaluer avec prudence. Télécharger uniquement depuis le site officiel ou les releases.

## Ce que ce n'est pas
Ce n'est pas un service VPN : aucun serveur n'est inclus.
Documentation surtout en chinois.

## Alternatives
- MetaCubeX/mihomo : le noyau seul, si une interface n'est pas nécessaire.

## Pour toi
À ignorer : outil réseau personnel, sans rôle dans une chaîne data ou MLOps.

