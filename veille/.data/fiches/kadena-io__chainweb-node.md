---
schema: 1
depot: kadena-io/chainweb-node
source_readme_sha: 297f1e665ba438a9
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker, beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [archivé, dernier commit ancien]
verdict: ignorer
---

# kadena-io/chainweb-node

> **Nœud de la blockchain Kadena** à preuve de travail parallélisée, désormais arrêtée.

## Le problème
Participer au réseau Kadena exigeait un nœud qui synchronise les chaînes et exécute les contrats Pact.

## Ce que ça fait vraiment
`ChainwebNode.hs` démarre, puis `Chainweb.hs` assemble réseau pair à pair, coupes, mineur et mempool.
Les transactions sont exécutées par PactService et persistées dans RocksDB.
Expose une API de service sur le port 1848.
Le mainnet a cessé de produire des blocs le 2025-11-15.

## Comment c'est branché
```mermaid
flowchart TD
  A["ChainwebNode.hs"] --> B["Chainweb.hs"]
  B --> C["CutDB.hs"]
  B --> D["Miner/Coordinator.hs"]
  D --> E["Mempool/InMem.hs"]
  D --> F["PactService.hs"]
  C --> G["BlockHeaderDB.hs"]
  G --> H["RocksDB.hs"]
```

## Essayer
```bash
docker run -d -p 443:443 -v chainweb-db:target=/root/.local/share/chainweb-node/mainnet01/0/ kadena/chainweb-node
chainweb-node --print-config > config.yaml
```

## Coût et pièges
2 cœurs, 4 Go de RAM et 250 Go de disque au minimum, avec IP publique.
Le minage demandait un ASIC.

## Ce que ce n'est pas
Ce n'est plus un réseau actif : mainnet arrêté et dépôt archivé.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car la chaîne est arrêtée ; seul intérêt, lire un système distribué en Haskell.

