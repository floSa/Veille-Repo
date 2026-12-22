---
schema: 1
depot: SagerNet/sing-box-for-apple
source_readme_sha: 548d6408047ca8a3
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# SagerNet/sing-box-for-apple

> Client iOS, macOS et tvOS expérimental pour la plateforme de proxy sing-box.

## Le problème
Utiliser sing-box sur un appareil Apple demande une interface et une extension réseau intégrées au système.

## Ce que ça fait vraiment
D'après le code, des applications iOS, macOS et tvOS partagent les vues SwiftUI et la base de profils. Les ordres passent en XPC vers des extensions de tunnel qui font circuler le trafic. Le README ne donne qu'une phrase.

## Comment c'est branché
```mermaid
flowchart TD
  SFI["SFI iOS"] --> APL["ApplicationLibrary"]
  SFM["SFM macOS"] --> APL
  SFT["SFT tvOS"] --> APL
  APL --> DB["Library/Database"]
  APL --> NET["Library/Network"]
  NET --> PTP["PacketTunnelProvider.swift"]
  NET --> HLP["HelperService"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. Il faut Xcode et une signature Apple avec les droits d'extension réseau pour compiler, plus un serveur proxy à soi. Licence à vérifier.

## Ce que ce n'est pas
Ce n'est pas un service VPN : aucun serveur fourni. La documentation est quasi absente du dépôt.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : outil réseau expérimental sans lien avec la donnée ou le ML.

