---
schema: 1
depot: getlantern/lantern
source_readme_sha: 4af2eb9ba4db1a9b
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft, dépend d'un SaaS]
verdict: ignorer
---

# getlantern/lantern

> **Application anti-censure** donnant accès à internet bloqué, sur ordinateur et mobile.

## Le problème
Dans certains pays, des sites et services sont inaccessibles sans outil de contournement.

## Ce que ça fait vraiment
Établit un tunnel VPN depuis des clients Android, iOS, macOS, Windows et Linux.
Un cœur Go partagé gère tunnel, sélection d'applications, serveurs privés et journaux.
Plusieurs liens de téléchargement assurent la redondance.

## Comment c'est branché
```mermaid
flowchart TD
  UI["MainActivity.kt"] --> VPN["LanternVpnService.kt"]
  VPN --> MOB["lantern-core/mobile/mobile.go"]
  MOB --> CORE["lantern-core/core.go"]
  CORE --> TUN["vpn_tunnel.go"]
  CORE --> PS["private-server/server.go"]
  CORE --> APPS["apps/apps.go"]
```

## Essayer
Aucune commande documentée : téléchargement par les liens du README.

## Coût et pièges
Application gratuite à télécharger ; offre payante probable mais non décrite dans le README. macOS 10.15 et 11 sont limités à d'anciennes versions non mises à jour.

## Ce que ce n'est pas
Pas un outil d'anonymat garanti.
Pas une bibliothèque à intégrer dans tes projets.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, car c'est un outil grand public contre la censure, sans lien avec tes pipelines.

