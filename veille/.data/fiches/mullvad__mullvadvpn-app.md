---
schema: 1
depot: mullvad/mullvadvpn-app
source_readme_sha: 8c61cbe222805040
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer, service tiers]
cout: payant
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft, dépend d'un SaaS]
verdict: surveiller
---

# mullvad/mullvadvpn-app

> **Client VPN officiel de Mullvad pour ordinateurs et mobiles, avec démon, interface et ligne de commande.**

## Le problème
Un client VPN mal conçu laisse fuir du trafic ou des requêtes DNS hors du tunnel.

## Ce que ça fait vraiment
Un démon Rust pilote pare-feu, DNS et tunnel WireGuard, avec résistance quantique, multihop et obfuscation.
Interfaces graphique Electron, ligne de commande, Android et iOS (implémentation séparée).
Le code est audité par des externes tous les deux ans, rapports publiés.

## Comment c'est branché
```mermaid
flowchart TD
  DESK["desktop/packages"] --> DAEMON["mullvad-daemon"]
  CLI["mullvad-cli"] --> DAEMON
  AND["android/app"] --> DAEMON
  DAEMON --> TALPID["talpid-core"]
  TALPID --> WG["talpid-wireguard"]
  IOS["ios/MullvadVPN"] --> MIOS["mullvad-ios"]
  MIOS --> TALPID
```

## Essayer
```bash
git clone https://github.com/mullvad/mullvadvpn-app.git
cd mullvadvpn-app
git submodule update --init
```

## Coût et pièges
Le code est libre sous GPL-3.0, mais l'usage passe par le service Mullvad.
Éviter le clonage récursif, très lourd ; sous GNOME l'icône peut demander une extension.

## Ce que ce n'est pas
Pas un VPN auto-hébergé ni un client générique : il est fait pour le service Mullvad.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller comme référence d'architecture Rust soignée, et à utiliser seulement si tu cherches un VPN commercial.

