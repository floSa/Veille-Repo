---
schema: 1
depot: rathole-org/rathole
source_readme_sha: 2eda155efc4e1059
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# rathole-org/rathole

> **Proxy inverse** en Rust pour exposer un service derrière un NAT via un serveur public.

## Le problème
Une machine derrière un routeur domestique n'est pas joignable depuis Internet.

## Ce que ça fait vraiment
Un serveur public et un client, configurés en TOML, relaient du TCP ou de l'UDP avec un jeton par service.
Chiffrement Noise ou TLS facultatif, transport WebSocket possible.
Rechargement à chaud de la configuration.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["main.rs"] --> CFG["config.rs"]
  CW["config_watcher.rs"] --> CFG
  CFG --> SRV["server.rs"]
  CFG --> CLT["client.rs"]
  SRV --> PRO["protocol.rs"]
  CLT --> PRO
  PRO --> TR["transport/"]
```

## Essayer
```bash
./rathole server.toml
./rathole client.toml
```

## Coût et pièges
Il faut un serveur à IP publique, à ta charge. Le transport par défaut est du TCP non chiffré : activer Noise ou TLS.

## Ce que ce n'est pas
Pas un VPN.
Les gains de débit du banc d'essai, mesurés en local, ne se retrouvent pas toujours sur un réseau réel.

## Alternatives
frp : usage très proche et référence de comparaison.
ngrok : même service, cité par le README.

## Pour toi
À surveiller : solution légère pour exposer un serveur d'inférence local, avec chiffrement activé.

