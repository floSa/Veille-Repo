---
schema: 1
depot: Mygod/VPNHotspot
source_readme_sha: 903ca4a80df144ab
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# Mygod/VPNHotspot

> **Application Android rootée** qui partage la connexion VPN par point d'accès ou répéteur.

## Le problème
Certains appareils, comme un Chromecast, ne savent pas utiliser un VPN.

## Ce que ça fait vraiment
Partage le VPN du téléphone par point d'accès ou répéteur Wi-Fi.
Identifie, surveille et bloque les clients connectés.
Un démon natif en Rust gère routage, DNS et NAT.
Nettoie ses règles à l'arrêt ou au redémarrage.

## Comment c'est branché
```mermaid
flowchart TD
  GR["build.gradle.kts"] --> APP["mobile/src"]
  APP --> ROOM["mobile/schemas"]
  APP --> D["vpnhotspotd"]
  CG[".cargo/config.toml"] --> D
  AOSP["external/aosp"] --> D
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit (Apache-2.0). Root obligatoire ; certaines fonctions exigent une installation en application système. Dépend d'API privées Android susceptibles de casser.

## Ce que ce n'est pas
Ce n'est pas un VPN : il partage celui que tu as déjà.
Contourner les limites de partage de connexion peut enfreindre ton forfait.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : outil réseau pour téléphone rooté, hors périmètre data et MLOps.

