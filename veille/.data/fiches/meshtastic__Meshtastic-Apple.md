---
schema: 1
depot: meshtastic/Meshtastic-Apple
source_readme_sha: d47021bc65bbadc9
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# meshtastic/Meshtastic-Apple

> **Client** Apple pour le réseau radio maillé LoRa Meshtastic, destiné aux possesseurs de radios.

## Le problème
Sans réseau mobile, communiquer demande des radios maillées et une application pour les piloter.

## Ce que ça fait vraiment
Messagerie de canal et directe via Bluetooth, TCP ou port série.
Carte des nœuds, configuration complète de la radio, télémétrie et intégration TAK.
Clients iOS, iPadOS, macOS, watchOS et visionOS.

## Comment c'est branché
```mermaid
flowchart TD
  APP["Meshtastic/"] --> SH["Shared/"]
  W["Watch App"] --> SH
  WID["Widgets/"] --> SH
  SH --> PROTO["MeshtasticProtobufs/"]
  PY["project.yml"] --> APP
  T["MeshtasticTests/"] --> APP
```

## Essayer
```sh
git clone git@github.com:meshtastic/Meshtastic-Apple.git
cd Meshtastic-Apple
./scripts/setup-hooks.sh
open Meshtastic.xcworkspace
```

## Coût et pièges
Application gratuite, mais une radio Meshtastic est nécessaire ; compiler demande Xcode sur Mac.

## Ce que ce n'est pas
Pas un réseau en soi ni un remplacement d'internet.
La recherche par IA dans l'aide exige iOS 26.

## Alternatives
Non documenté dans le README.

## Pour toi
À ignorer sauf si tu collectes des capteurs hors couverture réseau, car tout dépend de matériel radio dédié.

