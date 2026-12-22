---
schema: 1
depot: amadeusprotocol/node
source_readme_sha: d23de59b11f71990
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [Docker, beaucoup de RAM]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# amadeusprotocol/node

> **Nœud de la blockchain Amadeus**, écrit en Elixir, pour opérateurs et développeurs de contrats.

## Le problème
Participer à ce réseau ou y tester des contrats suppose de faire tourner un nœud.

## Ce que ça fait vraiment
Construit par conteneur un binaire `amadeusd`, lance un testnet local avec API RPC, déploie des contrats RISC-V d'exemple et fournit un pont vers l'EVM. Le README détaille le réglage système (UDP, limites, service systemd).

## Comment c'est branché
```mermaid
flowchart TD
  df["ex/build.Dockerfile"] --> sh["ex/build.sh"]
  sh --> lib["ex/lib"]
  nat["ex/native"] --> lib
  contr["contract_samples/riscv"] --> lib
  lib --> rel["bridge/relayer"]
  rel --> evm["bridge/evm"]
```

## Essayer
```bash
podman build --tag erlang_builder -f build.Dockerfile
./build.sh
TESTNET=true WORKFOLDER=/tmp/testnet HTTP_IPV4=127.0.0.1 HTTP_PORT=80  ./amadeusd
```

## Coût et pièges
Réglages système lourds, service conseillé en root. Le testnet du README désactive la sécurité web de Chrome : à isoler.

## Ce que ce n'est pas
Pas un produit stable : projet de recherche expérimental, sans garantie, interdit aux pays et personnes sous sanctions.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : blockchain sans licence, et les consignes du testnet sont risquées.

