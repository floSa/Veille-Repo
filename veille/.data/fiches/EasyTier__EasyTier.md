---
schema: 1
depot: EasyTier/EasyTier
source_readme_sha: 86b481b351235b2e
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# EasyTier/EasyTier

> **Réseau privé virtuel** décentralisé en Rust, pour relier des machines derrière des NAT.

## Le problème
Joindre un serveur ou un poste GPU derrière un routeur demande une IP publique ou un service central.

## Ce que ça fait vraiment
Chaque nœud est égal ; il rejoint le réseau via n'importe quel autre nœud.
Traversée de NAT avec relais si le pair à pair échoue, partage de sous-réseaux, chiffrement AES-GCM ou WireGuard.
Administration par ligne de commande, interface graphique ou console web.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["easytier-cli et easytier-core"] --> CORE["easytier/"]
  GUI["easytier-gui"] --> CORE
  WEB["easytier-web"] --> CORE
  MOB["tauri-plugin-vpnservice"] --> CORE
  CORE --> WG["portail WireGuard"]
```

## Essayer
```bash
cargo install --git https://github.com/EasyTier/EasyTier.git easytier
sudo easytier-core -i 10.144.144.1
easytier-cli peer
```

## Coût et pièges
Droits administrateur requis. Les nœuds partagés gratuits relaient le trafic et sont gérés par la communauté. Choisir un nom et un secret de réseau forts, pas `abc`.

## Ce que ce n'est pas
Pas un VPN d'anonymisation de la navigation.
Le README ne documente pas d'audit de sécurité.

## Alternatives
ZeroTier : réseau virtuel mondial établi.
TailScale : configuration réseau simplifiée.

## Pour toi
À surveiller : pratique pour atteindre une machine GPU distante, à comparer aux alternatives avant tout usage professionnel.

