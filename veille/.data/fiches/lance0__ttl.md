---
schema: 1
depot: lance0/ttl
source_readme_sha: 38acce2b46a73da2
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: adopter
---

# lance0/ttl

> **Traceroute continu avec diagnostics**, en terminal, pour qui débogue un problème réseau.

## Le problème
Un traceroute ponctuel ne montre ni les pertes intermittentes, ni un trou MTU dans un VPN, ni un routage qui oscille.

## Ce que ça fait vraiment
Sonde une ou plusieurs cibles en continu et tient perte, latence et gigue par saut. Signale NAT, MTU, chemins ECMP, limitation ICMP, routes instables, ASN et points d'échange. Interface TUI ou mode sans écran : JSON, CSV, rapport, métriques Prometheus.

## Comment c'est branché
```mermaid
flowchart TD
  M["src/main.rs"] --> E["src/trace/engine.rs"]
  E --> P["src/probe/"]
  P --> R["src/trace/receiver.rs"]
  R --> S["src/state/session.rs"]
  L["src/lookup/"] --> S
  S --> T["src/tui"]
  S --> MX["src/metrics.rs"]
```

## Essayer
```bash
brew install ttl
sudo setcap cap_net_raw+ep "$(command -v ttl)"
ttl 8.8.8.8
ttl 1.1.1.1 -c 100 --report
```

## Coût et pièges
Gratuit. Exige les sockets bruts : `CAP_NET_RAW` sous Linux, `sudo` sous macOS et BSD. `cargo install` demande Rust 1.88 ou plus. Relire le script d'installation avant de l'exécuter.

## Ce que ce n'est pas
Pas un scanner de ports ni un outil de supervision complet. Les drapeaux sont des heuristiques à confirmer. L'enrichissement interroge des sources externes.

## Alternatives
- Trippy : autre traceroute en terminal, comparé dans la documentation.
- MTR : l'outil classique.
- NextTrace : également comparé.

## Pour toi
Adopter pour diagnostiquer un transfert lent ou un appel d'API instable : un binaire, sortie JSON et métriques Prometheus exploitables.

